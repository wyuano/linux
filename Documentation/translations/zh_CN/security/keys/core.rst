.. SPDX-License-Identifier: GPL-2.0
.. include:: ../../disclaimer-zh_CN.rst

:Original: Documentation/security/keys/core.rst

================
内核密钥保留服务
================

此服务允许将加密密钥、认证令牌、跨域用户映射及类似内容缓存在内核中，供文件
系统和其他内核服务使用。

该服务支持密钥环。密钥环是一种特殊密钥，可以保存指向其他密钥的链接。每个
进程都有三个标准密钥环订阅，内核服务可以从中搜索相关密钥。

启用以下配置即可开启密钥服务：

	“Security options”/“Enable access key retention support”（CONFIG_KEYS）

本文包含以下章节：

.. contents:: :local:


密钥概述
========

在本文中，密钥代表加密数据、认证令牌、密钥环等对象。内核使用 ``struct key`` 表
示密钥。

每个密钥都有若干属性：

	- 序列号。
	- 类型。
	- 描述（用于在搜索中匹配密钥）。
	- 访问控制信息。
	- 到期时间。
	- 负载。
	- 状态。


  * 每个密钥都会获得一个 ``key_serial_t`` 类型的序列号，该序列号在密钥的
    生命周期内唯一。所有序列号都是非零的 32 位正整数。

    用户空间程序可以使用密钥序列号访问密钥，但须通过权限检查。

  * 每个密钥都属于一种已定义的“类型”。在添加或使用某类型的密钥之前，内核
    服务（例如文件系统）必须在内核中注册该类型。用户空间程序不能直接定义
    新类型。

    内核使用 ``struct key_type`` 表示密钥类型，定义了可对该类型密钥执行
    的若干操作。

    如果从系统中移除某个类型，该类型的所有密钥都会失效。

  * 每个密钥都有一段描述，应为可打印的字符串。密钥类型提供一项用于将
    密钥描述与条件字符串进行匹配的操作。

  * 每个密钥都有一个所有者用户 ID、组 ID 和权限掩码。它们用于决定用户空间进程
    对密钥执行哪些操作，以及内核服务能否找到该密钥。

  * 密钥类型的实例化函数可以为每个密钥设置特定到期时间。密钥也可以永久
    有效。

  * 每个密钥都可以有一个负载。负载是表示实际“密钥”内容的一组数据。对于密钥环，
    负载是密钥环所链接密钥的列表；对于用户定义的密钥，负载是一段任意数据块。

    负载并非必需；事实上，负载可以只是直接存储在 ``struct key`` 中的一个
    值。

    实例化密钥时，会将一段数据传给该密钥类型的实例化函数，由该函数再以某种方式
    创建密钥的负载。

    类似地，当用户空间在获得许可后要读回密钥内容时，会调用另一个密钥类型
    操作，将密钥所附负载转换回数据块。

  * 每个密钥可以处于以下基本状态之一：

      * 未实例化。密钥存在，但尚未附加任何数据。从用户空间请求的密钥会处于
        此状态。

      * 已实例化。这是正常状态。密钥已完全构造，并附有数据。

      * 负状态。这是相对短暂的状态。密钥用于记录此前对用户空间的向上调用
        失败，并对密钥查找进行限流。负状态密钥可以更新为正常状态。

      * 已到期。密钥可以设置有效期。超过有效期后，密钥会转入此状态。已到期
        密钥可以更新回正常状态。

      * 已撤销。用户空间操作可以使密钥进入此状态。除了解除链接外，无法再找到
        或操作该密钥。

      * 已死亡。密钥类型已注销，因此该密钥不再有用。

后三种状态的密钥会被垃圾回收。参见“垃圾回收”一节。


密钥服务概述
============

除密钥外，密钥服务还提供若干功能：

  * 密钥服务定义三种特殊密钥类型：

    (+) ``keyring``

        密钥环是包含其他密钥列表的特殊密钥。可以通过多个系统调用修改密钥环
        列表。创建密钥环时不应为其提供负载。

    (+) ``user``

        此类型密钥的描述和负载都是任意数据块。用户空间可以创建、更新和读取
        这些密钥；它们并非给内核服务使用。

    (+) ``logon``

        与 ``user`` 密钥类似，``logon`` 密钥的负载也是任意数据块。它用于
        存储内核可以访问、而用户空间程序不能访问的机密。

        描述可以是任意的，但必须以一个非零长度、用于说明密钥“子类”的
        字符串为前缀。子类和描述其余部分之间以 ``:`` 分隔。用户空间可以
        创建和更新 ``logon`` 密钥，但负载只能从内核空间读取。

  * 每个进程订阅三个密钥环：线程专用密钥环、进程专用密钥环和会话专用
    密钥环。

    发生任何形式的 ``clone``、``fork``、``vfork`` 或 ``execve`` 时，子进程
    都会丢弃线程专用密钥环。只有需要时才会创建新密钥环。

    在 ``clone``、``fork`` 或 ``vfork`` 时，子进程的进程专用密钥环会替换为
    空密钥环；除非提供了 ``CLONE_THREAD``，此时共享该密钥环。``execve``
    也会丢弃进程的进程专用密钥环并创建一个新密钥环。

    会话专用密钥环会跨 ``clone``、``fork``、``vfork`` 和 ``execve`` 保留，
    即使后者执行的是 set-UID 或 set-GID 二进制文件也一样。不过，进程可以通过
    使用 ``PR_JOIN_SESSION_KEYRING`` 将当前会话密钥环替换为新密钥环。
    可以请求一个新的匿名密钥环，也可以尝试创建或加入具有指定名称的密钥环。

    当线程的真实 UID 和 GID 改变时，其线程密钥环的所有权也会改变。

  * 系统中每个常驻用户 ID 都拥有两个特殊密钥环：用户专用密钥环和默认用户
    会话密钥环。默认会话密钥环初始化时包含指向用户专用密钥环的链接。

    进程改变真实 UID 时，如果它此前没有会话密钥，就会订阅新 UID 的默认
    会话密钥。

    如果进程在没有会话密钥时尝试访问该会话密钥，就会订阅其当前 UID 的默认
    会话密钥。

  * 每个用户都有两项配额，用于跟踪其所拥有的密钥。其中一项限制密钥和密钥
    环总数，另一项限制描述和负载可以占用的空间总量。

    用户可以通过 procfs 文件查看这些信息和其他统计信息。root 用户还可以
    通过 sysctl 文件修改配额上限（参见“新增的 ProcFS 文件”一节）。

    进程专用和线程专用密钥环不计入用户配额。

    如果某个以某种方式修改密钥或密钥环的系统调用会导致用户超出配额，则拒绝
    该操作并返回 EDQUOT 错误。

  * 提供系统调用接口，用户空间程序可通过它创建和操作密钥及密钥环。

  * 提供内核接口，服务可通过它注册类型和搜索密钥。

  * 提供一种机制，使内核发起的搜索可以向用户空间回调，请求一个在进程密钥
    环中找不到的密钥。

  * 提供一个可选文件系统，可通过它查看和操作密钥数据库。


密钥访问权限
============

密钥具有所有者用户 ID、组访问 ID 和权限掩码。权限掩码分别为持有者、用户、
组和其他访问者提供最多八位，其中每组八位只定义了六位。授予的权限如下：

  * 查看（View）

    允许查看密钥或密钥环的属性，包括密钥类型和描述。

  * 读取（Read）

    允许查看密钥负载或密钥环所链接密钥的列表。

  * 写入（Write）

    允许实例化或更新密钥负载，或者向密钥环添加链接或从中删除链接。

  * 搜索（Search）

    允许搜索密钥环并找到密钥。搜索只能递归进入已设置搜索权限的嵌套密钥环。

  * 链接（Link）

    允许链接到密钥或密钥环。要创建从密钥环到密钥的链接，进程必须拥有密钥
    环的写入权限和密钥的链接权限。

  * 设置属性（Set Attribute）

    允许更改密钥的 UID、GID 和权限掩码。

要更改所有权、组 ID 或权限掩码，需要密钥所有者或具有系统管理员能力。


SELinux 支持
============

SELinux 新增了 ``key`` 安全类，从而可以对在不同上下文中创建的密钥实施强制
访问控制。此支持仍处于初步阶段，在不久的将来可能发生较大变化。目前，SELinux
同样提供上述所有基本权限，调用 SELinux 需在完成所有基本权限检查之后。

文件 ``/proc/self/attr/keycreate`` 的值会影响新建密钥的标签。如果文件内容
内容是有效的 SELinux 安全上下文，新建密钥就使用该上下文；否则使用发起创建请
求的任务当前的安全上下文。要为新密钥指定某个特定安全上下文，任务还必须拥有密
钥安全类中的 create 权限。

当且仅当登录程序经过修改，能在登录过程中正确初始化 ``keycreate`` 时，与
用户关联的默认密钥环才会使用用户的默认上下文作为标签。否则，它们会使用登录
程序本身的上下文作为标签。

不过，与 root 用户关联的默认密钥环使用默认内核上下文作为标签，因为它们在
启动过程早期、root 尚未来得及登录前便已创建。

与新线程关联的各密钥环使用相应线程的上下文作为标签，会话密钥环和进程密钥环
也以类似方式处理。


新增的 ProcFS 文件
==================

procfs 中新增了两个文件，管理员可通过它们了解密钥服务的状态：

  * ``/proc/keys``

    此文件列出读取它的任务当前可查看的密钥，并给出密钥类型、描述和权限等
    信息。无法以这种方式查看密钥负载，但可能会给出负载的一些信息。

    只有密钥自身的权限允许读取该列表的进程查看时，该密钥才会被列出；该进程
    不必持有它。LSM 仍会进行安全检查，并可能进一步滤除不允许该进程查看的密钥。

    文件内容如下所示::

	SERIAL   FLAGS  USAGE EXPY PERM     UID   GID   TYPE      DESCRIPTION: SUMMARY
	00000001 I-----    39 perm 1f3f0000     0     0 keyring   _uid_ses.0: 1/4
	00000002 I-----     2 perm 1f3f0000     0     0 keyring   _uid.0: empty
	00000007 I-----     1 perm 1f3f0000     0     0 keyring   _pid.1: empty
	0000018d I-----     1 perm 1f3f0000     0     0 keyring   _pid.412: empty
	000004d2 I--Q--     1 perm 1f3f0000    32    -1 keyring   _uid.32: 1/4
	000004d3 I--Q--     3 perm 1f3f0000    32    -1 keyring   _uid_ses.32: empty
	00000892 I--QU-     1 perm 1f000000     0     0 user      metal:copper: 0
	00000893 I--Q-N     1  35s 1f3f0000     0     0 user      metal:silver: 0
	00000894 I--Q--     1  10h 003f0000     0     0 user      metal:gold: 0

    标志含义如下::

	I	已实例化
	R	已撤销
	D	已死亡
	Q	计入用户配额
	U	正在通过用户空间回调构造
	N	负状态密钥


  * ``/proc/key-users``

    此文件列出系统中每个至少拥有一个密钥的用户的跟踪数据，包括配额信息和
    统计信息::

	[root@andromeda root]# cat /proc/key-users
	0:     46 45/45 1/100 13/10000
	29:     2 2/2 2/100 40/10000
	32:     2 2/2 2/100 40/10000
	38:     2 2/2 2/100 40/10000

    每行格式如下::

	<UID>:			适用的用户 ID
	<usage>			结构体引用计数
	<inst>/<keys>		密钥总数及其中已实例化的数量
	<keys>/<max>		密钥数量配额
	<bytes>/<max>		密钥大小配额


此外还新增了四个 sysctl 文件，用于控制密钥配额上限：

  * ``/proc/sys/kernel/keys/root_maxkeys``
    ``/proc/sys/kernel/keys/root_maxbytes``

    这些文件保存 root 可以拥有的最大密钥数量，以及 root 可以在这些密钥中
    存储的数据总字节数上限。

  * ``/proc/sys/kernel/keys/maxkeys``
    ``/proc/sys/kernel/keys/maxbytes``

    这些文件保存每个非 root 用户可以拥有的最大密钥数量，以及每个用户可以
    在其密钥中存储的数据总字节数上限。

root 可以向相应文件写入十进制数字字符串形式的新上限来修改这些值。


用户空间系统调用接口
====================

用户空间可通过三个系统调用直接管理密钥：``add_key``、``request_key`` 和
``keyctl``。其中，``keyctl`` 支持多种密钥操作。

直接指定某个密钥时，用户空间程序应使用其序列号（一个 32 位正整数）。
此外，还可以使用以下特殊值，引用与调用进程关联的特殊密钥或密钥环::

	常量				值	所引用的密钥
	==============================	======	===========================
	KEY_SPEC_THREAD_KEYRING		-1	线程专用密钥环
	KEY_SPEC_PROCESS_KEYRING	-2	进程专用密钥环
	KEY_SPEC_SESSION_KEYRING	-3	会话专用密钥环
	KEY_SPEC_USER_KEYRING		-4	UID 专用密钥环
	KEY_SPEC_USER_SESSION_KEYRING	-5	UID 会话密钥环
	KEY_SPEC_GROUP_KEYRING		-6	GID 专用密钥环
	KEY_SPEC_REQKEY_AUTH_KEY	-7	已接受的 request_key()
						授权密钥
	KEY_SPEC_REQUESTOR_KEYRING	-8	request_key() 目标密钥环

还有一些值引用特定内核密钥环，而非调用者所属的任何对象。这些密钥环没有链接
到任何密钥环，因此搜索无法到达它们，ID 是命名它们的唯一方法::

	常量				值	所引用的密钥
	==============================	======	===========================
	KEY_SPEC_BPF_KEYRING		-9	“.bpf”密钥环
	KEY_SPEC_DM_VERITY_KEYRING	-10	“.dm-verity”密钥环
	KEY_SPEC_FS_VERITY_KEYRING	-11	“.fs-verity”密钥环


主要系统调用如下：

  * 创建具有指定类型、描述和负载的新密钥，并将其加入指定密钥环::

	key_serial_t add_key(const char *type, const char *desc,
			     const void *payload, size_t plen,
			     key_serial_t keyring);

    如果密钥环中已有与拟议密钥类型和描述相同的密钥，本调用会尝试使用给定
    负载更新它；如果密钥类型不支持更新功能，则返回 EEXIST 错误。要更新该
    密钥，进程还必须拥有密钥的写入权限。新密钥会授予全部用户权限，但不授予
    组或第三方权限。

    如果没有这样的密钥，本调用会创建指定类型和描述的新密钥，用提供的负载
    将其初始化，再将其链接到目标密钥环。此时进程必须拥有目标密钥环的写权限，
    否则调用会失败。

    如果密钥类型支持根据负载生成描述，那么当描述为 ``NULL`` 或空字符串时，
    该类型会尝试自行生成描述。

    负载可以省略：如果密钥类型不需要负载，负载指针可以为 ``NULL``。
    ``plen`` 指定负载长度；负载为空时可以设为零。

    要创建密钥环，可将类型指定为 ``keyring``，将描述设为密钥环名称
    （也可设为 ``NULL``），并将载荷设为 ``NULL``。

    指定 ``user`` 类型可以创建用户自定义密钥。建议在描述开头加上表示
    数据类型的标识符及冒号，例如 Kerberos 5 票据授予票据可使用
    ``krb5tgt:`` 前缀。

    其他密钥类型必须事先由文件系统等内核服务向内核注册。

    成功时，返回新创建或已更新密钥的 ID。


  * 在进程的密钥环中搜索密钥，并可能向用户空间发出调用来创建它::

	key_serial_t request_key(const char *type, const char *description,
				 const char *callout_info,
				 key_serial_t dest_keyring);

    此函数按线程、进程、会话的顺序搜索进程的所有密钥环，查找匹配密钥。其
    工作方式与 ``KEYCTL_SEARCH`` 非常相似，包括可选择将找到的密钥挂接到
    某个密钥环。

    如果找不到密钥且 ``callout_info`` 不为 NULL，就会调用
    ``/sbin/request-key`` 尝试获取密钥，并将 ``callout_info`` 字符串作为
    参数传给该程序。

    要将密钥链接到目标密钥环，密钥必须向调用者授予链接权限，密钥环必须授予
    写入权限。

    另请参阅 ``Documentation/security/keys/request-key.rst``。


``keyctl`` 系统调用的功能如下：

  * 为当前进程将特殊密钥 ID 映射为实际密钥 ID::

	key_serial_t keyctl(KEYCTL_GET_KEYRING_ID, key_serial_t id,
			    int create);

    查找 ``id`` 指定的特殊密钥（必要时创建），如果找到的密钥或密钥环存在，
    则返回其 ID。

    如果密钥尚不存在，当 ``create`` 非零时会创建密钥；当 ``create`` 为零时
    返回 ENOKEY 错误。


  * 使用新密钥环替换本进程订阅的会话密钥环::

	key_serial_t keyctl(KEYCTL_JOIN_SESSION_KEYRING, const char *name);

    如果 ``name`` 为 NULL，则创建一个匿名密钥环，将其作为进程的会话密钥环
    挂接，并替换旧会话密钥环。

    如果 ``name`` 不为 NULL，并且存在同名密钥环，则进程尝试将其挂接为会话
    密钥环；如果不允许则返回错误。若同名密钥环不存在，则新建该名称的密钥环
    并挂接为会话密钥环。

    要挂接到命名密钥环，该密钥环必须针对进程的所有权授予搜索权限。

    成功时返回新会话密钥环的 ID。


  * 更新指定密钥::

	long keyctl(KEYCTL_UPDATE, key_serial_t key, const void *payload,
		    size_t plen);

    此调用尝试使用给定载荷更新指定密钥；如果密钥类型不支持此功能，则返回
    EOPNOTSUPP 错误。要更新密钥，进程还必须拥有该密钥的写入权限。

    载荷长度为 ``plen``，与 ``add_key()`` 一样，它可以不存在或为空。


  * 撤销密钥::

	long keyctl(KEYCTL_REVOKE, key_serial_t key);

    此调用使密钥不再可用于后续操作。此后尝试使用该密钥会得到 EKEYREVOKED
    错误，并且无法再找到该密钥。


  * 更改密钥所有权::

	long keyctl(KEYCTL_CHOWN, key_serial_t key, uid_t uid, gid_t gid);

    此函数允许更改密钥的所有者 ID 和组 ID。可以将 ``uid`` 或 ``gid`` 中的
    任意一个设为 -1，以禁止更改对应字段。

    只有超级用户能将密钥所有者改为当前所有者之外的用户。同样，只有超级用户
    能将密钥组 ID 改为调用进程的组 ID 或其组列表成员以外的组。


  * 更改密钥的权限掩码::

	long keyctl(KEYCTL_SETPERM, key_serial_t key, key_perm_t perm);

    此函数允许密钥所有者或超级用户更改密钥的权限掩码。

    只允许设置可用的位；如果设置了其他位，则返回 EINVAL 错误。


  * 描述密钥::

	long keyctl(KEYCTL_DESCRIBE, key_serial_t key, char *buffer,
		    size_t buflen);

    此函数在给定缓冲区中以字符串形式返回密钥属性摘要，但不包含载荷数据。

    除非发生错误，否则它总会返回能够生成的数据量，即使缓冲区太小；但复制到
    用户空间的数据不会超过请求量。如果缓冲区指针为 NULL，则不会进行复制。

    进程必须拥有密钥的查看权限，此函数才能成功。

    成功时，缓冲区中会写入以下格式的字符串::

	<type>;<uid>;<gid>;<perm>;<description>

    其中 ``type`` 和 ``description`` 是字符串，``uid`` 和 ``gid`` 是十进制
    数，``perm`` 是十六进制数。如果缓冲区足够大，字符串末尾会包含 NUL
    字符。

    可以使用以下方式解析::

	sscanf(buffer, "%[^;];%d;%d;%o;%s", type, &uid, &gid, &mode, desc);


  * 清空密钥环::

	long keyctl(KEYCTL_CLEAR, key_serial_t keyring);

    此函数清除挂接到密钥环的密钥列表。调用进程必须拥有密钥环的写入权限，
    且目标必须是密钥环，否则返回 ENOTDIR 错误。

    如果特殊内核密钥环具有适当标记，并且用户拥有 ``CAP_SYS_ADMIN`` 能力，
    此函数也可用于清空这些密钥环。DNS 解析器缓存密钥环就是一个例子。


  * 将密钥链接到密钥环::

	long keyctl(KEYCTL_LINK, key_serial_t keyring, key_serial_t key);

    此函数创建从密钥环到密钥的链接。进程必须拥有密钥环的写入权限和密钥的
    链接权限。

    如果目标不是密钥环，则返回 ENOTDIR 错误；如果密钥环已满，则返回 ENFILE
    错误。

    链接过程会检查密钥环嵌套。如果嵌套看起来过深，则返回 ELOOP；如果链接会
    引入环路，则返回 EDEADLK。

    添加新密钥时，密钥环中所有类型和描述均与新密钥匹配的密钥链接都会被
    丢弃。


  * 将密钥从一个密钥环移动到另一个密钥环::

	long keyctl(KEYCTL_MOVE,
		    key_serial_t id,
		    key_serial_t from_ring_id,
		    key_serial_t to_ring_id,
		    unsigned int flags);

    将 ``id`` 指定的密钥从 ``from_ring_id`` 指定的密钥环移动到
    ``to_ring_id`` 指定的密钥环。如果两个密钥环相同，则不执行任何操作。

    ``flags`` 中可以设置 ``KEYCTL_MOVE_EXCL``；若目标密钥环中存在匹配密钥，
    这会使操作以 EEXIST 失败。否则会替换该密钥。

    此函数要成功，进程必须拥有密钥的链接权限，并拥有两个密钥环的写入权限。
    ``KEYCTL_LINK`` 可能产生的所有错误也适用于这里的目标密钥环。


  * 从另一个密钥环解除密钥或密钥环的链接::

	long keyctl(KEYCTL_UNLINK, key_serial_t keyring, key_serial_t key);

    此函数在密钥环中查找指向指定密钥的第一个链接，找到后将其删除。指向该
    密钥的后续链接会被忽略。进程必须拥有密钥环的写入权限。

    如果目标不是密钥环，则返回 ENOTDIR；如果其中不存在该密钥，则返回
    ENOENT。


  * 在密钥环树中搜索密钥::

	key_serial_t keyctl(KEYCTL_SEARCH, key_serial_t keyring,
			    const char *type, const char *description,
			    key_serial_t dest_keyring);

    此函数搜索以指定密钥环为根的密钥环树，直至找到符合类型和描述条件的密钥。
    搜索会先检查每个密钥环中的密钥，然后再递归进入其子密钥环。

    进程必须拥有顶层密钥环的搜索权限，否则返回 EACCES 错误。搜索只会递归
    进入进程拥有搜索权限的密钥环，也只能匹配进程拥有搜索权限的密钥和密钥
    环。如果指定对象不是密钥环，则返回 ENOTDIR。

    如果搜索成功且提供了目标密钥环（非零 ID），函数会尝试将找到的密钥链接
    到该密钥环。此时同样适用 ``KEYCTL_LINK`` 的所有约束。

    搜索失败时返回 ENOKEY、EKEYREVOKED 或 EKEYEXPIRED。成功时返回结果密钥
    ID。


  * 从密钥读取载荷数据::

	long keyctl(KEYCTL_READ, key_serial_t keyring, char *buffer,
		    size_t buflen);

    此函数尝试将指定密钥的载荷数据读入缓冲区。进程必须拥有密钥的读取权限。

    返回的数据会由密钥类型处理成适合展示的形式。例如，密钥环会返回一个
    ``key_serial_t`` 项数组，表示其订阅的所有密钥 ID；用户定义密钥类型会
    原样返回数据。如果密钥类型未实现此功能，则返回 EOPNOTSUPP 错误。

    如果指定缓冲区太小，则返回所需的缓冲区大小。请注意，此时缓冲区内容可能
    已经以某种未定义的方式被覆盖。

    否则，函数成功时返回复制到缓冲区的数据量。


  * 实例化部分构造的密钥::

	long keyctl(KEYCTL_INSTANTIATE, key_serial_t key,
		    const void *payload, size_t plen,
		    key_serial_t keyring);
	long keyctl(KEYCTL_INSTANTIATE_IOV, key_serial_t key,
		    const struct iovec *payload_iov, unsigned ioc,
		    key_serial_t keyring);

    如果内核回调用户空间以完成密钥实例化，用户空间应在被调用进程返回前使用
    此调用为密钥提供数据，否则密钥会被自动标记为负状态。

    要实例化密钥，进程必须拥有密钥的写入权限，并且密钥必须尚未实例化。

    如果指定了密钥环（非零），密钥还会被链接到该密钥环；此时同样适用
    ``KEYCTL_LINK`` 的所有约束。

    ``payload`` 和 ``plen`` 参数与 ``add_key()`` 一样描述载荷数据。

    ``payload_iov`` 和 ``ioc`` 参数使用 iovec 数组而不是单个缓冲区描述载荷
    数据。


  * 对部分构造的密钥进行负实例化::

	long keyctl(KEYCTL_NEGATE, key_serial_t key,
		    unsigned timeout, key_serial_t keyring);
	long keyctl(KEYCTL_REJECT, key_serial_t key,
		    unsigned timeout, unsigned error, key_serial_t keyring);

    如果内核回调用户空间以完成密钥实例化，而用户空间无法满足请求，就应在被
    调用进程返回前使用此调用将密钥标记为负状态。

    要实例化密钥，进程必须拥有密钥的写入权限，并且密钥必须尚未实例化。

    如果指定了密钥环（非零），密钥还会被链接到该密钥环；此时同样适用
    ``KEYCTL_LINK`` 的所有约束。

    如果拒绝密钥，在该密钥到期前，未来对它的搜索都会返回指定错误码。否定
    密钥等同于以 ENOKEY 作为错误码拒绝密钥。


  * 设置默认的请求密钥目标密钥环::

	long keyctl(KEYCTL_SET_REQKEY_KEYRING, int reqkey_defl);

    此调用设置本线程隐式请求的密钥默认挂接到哪个密钥环。``reqkey_defl`` 应为
    以下常量之一::

	常量					值	新的默认密钥环
	======================================	======	=======================
	KEY_REQKEY_DEFL_NO_CHANGE		-1	不更改
	KEY_REQKEY_DEFL_DEFAULT			0	默认 [1]
	KEY_REQKEY_DEFL_THREAD_KEYRING		1	线程密钥环
	KEY_REQKEY_DEFL_PROCESS_KEYRING		2	进程密钥环
	KEY_REQKEY_DEFL_SESSION_KEYRING		3	会话密钥环
	KEY_REQKEY_DEFL_USER_KEYRING		4	用户密钥环
	KEY_REQKEY_DEFL_USER_SESSION_KEYRING	5	用户会话密钥环
	KEY_REQKEY_DEFL_GROUP_KEYRING		6	组密钥环

    成功时返回旧的默认值；如果 ``reqkey_defl`` 不是上述值之一，则返回 EINVAL
    错误。

    ``request_key()`` 系统调用指定的密钥环可以覆盖默认密钥环。

    请注意，此设置会跨 ``fork``/``exec`` 继承。

    [1] 默认值为：如果存在线程密钥环则使用它；否则，如果存在进程密钥环则
    使用它；否则，如果存在会话密钥环则使用它；再否则，使用用户默认会话
    密钥环。


  * 设置密钥超时::

	long keyctl(KEYCTL_SET_TIMEOUT, key_serial_t key, unsigned timeout);

    此调用设置或清除密钥的超时。``timeout`` 可以为 0，以清除超时；也可以是
    秒数，将到期时间设置为从现在起相应的时长。

    进程必须拥有密钥的属性修改权限才能设置超时。此函数不能为负状态、已撤销
    或已到期的密钥设置超时。


  * 接受实例化密钥所需的授权::

	long keyctl(KEYCTL_ASSUME_AUTHORITY, key_serial_t key);

    此调用接受或放弃实例化指定密钥所需的授权。仅当线程的某个密钥环中拥有
    与指定密钥关联的授权密钥时，才能接受授权。

    接受授权后，密钥搜索还会使用请求者的安全标签、UID、GID 和组，搜索请求
    者的密钥环。

    如果所请求的授权不可用，则返回 EPERM；如果目标密钥已经实例化，导致授权
    已被撤销，同样返回 EPERM。

    如果指定密钥为 0，则放弃当前接受的所有授权。

    接受的授权密钥会跨 ``fork`` 和 ``exec`` 继承。


  * 获取附加到密钥的 LSM 安全上下文::

	long keyctl(KEYCTL_GET_SECURITY, key_serial_t key, char *buffer,
		    size_t buflen)

    此函数在给定缓冲区中返回一个表示附加到密钥的 LSM 安全上下文的字符串。

    除非发生错误，否则它总是返回本可生成的数据量，即使该数据量大于缓冲区；
    但复制到用户空间的数据不会超过请求的大小。如果缓冲区指针为 NULL，则不
    进行复制。

    如果缓冲区足够大，字符串末尾会包含一个 NUL 字符，返回的计数也包括该
    字符。如果没有启用 LSM，则返回空字符串。

    进程必须拥有密钥的查看权限，此函数才能成功。


  * 将调用进程的会话密钥环安装到其父进程::

	long keyctl(KEYCTL_SESSION_TO_PARENT);

    此函数尝试将调用进程的会话密钥环安装到调用进程的父进程，替换父进程
    当前的会话密钥环。

    调用进程必须与其父进程具有相同的所有者，密钥环必须与调用进程具有相同
    的所有者，调用进程必须拥有密钥环的 LINK 权限，并且活动的 LSM 模块不能
    拒绝该操作；否则返回 EPERM 错误。

    如果内存不足以完成操作，则返回 ENOMEM；否则返回 0 表示成功。

    父进程下次离开内核并恢复执行用户空间代码时，密钥环会被替换。


  * 使密钥失效::

	long keyctl(KEYCTL_INVALIDATE, key_serial_t key);

    此函数将密钥标记为失效，然后唤醒垃圾回收器。垃圾回收器会立即从所有
    密钥环中移除失效密钥，并在其引用计数降至零时将其删除。

    标记为失效的密钥会立即对普通密钥操作不可见，但在被删除前仍可见于
    ``/proc/keys``（以 ``i`` 标志标记）。

    进程必须拥有密钥的搜索权限，此函数才能成功。


  * 计算 Diffie-Hellman 共享秘密或公钥::

	long keyctl(KEYCTL_DH_COMPUTE, struct keyctl_dh_params *params,
		    char *buffer, size_t buflen, struct keyctl_kdf_params *kdf);

    ``params`` 结构体包含三个密钥的序列号::

	 - 双方都知道的素数 p
	 - 本地私钥
	 - 基整数，可以是共享生成元，也可以是远端公钥

    计算的值为::

	result = base ^ private (mod prime)

    如果 ``base`` 是共享生成元，结果就是本地公钥；如果 ``base`` 是远端
    公钥，结果就是共享秘密。

    如果参数 ``kdf`` 为 NULL，则适用以下规则：

	 - 缓冲区长度必须至少等于素数的长度，或者为零。

	 - 如果缓冲区长度非零，成功计算并将结果复制到缓冲区后，返回结果长度；
	   如果缓冲区长度为零，则返回所需的最小缓冲区长度。

    ``kdf`` 参数允许调用者对 Diffie-Hellman 计算应用密钥派生函数（KDF），
    并且只向调用者返回 KDF 的结果。KDF 由 ``struct keyctl_kdf_params``
    描述如下：

	 - ``char *hashname`` 指定一个以 NUL 结尾的字符串，用来标识从内核
	   Crypto API 中选取并用于 KDF 操作的哈希。KDF 实现符合 SP800-56A，
	   也符合 SP800-108（计数器模式 KDF）。

	 - ``char *otherinfo`` 指定 SP800-56A 第 5.8.1.2 节所述的 OtherInfo
	   数据。缓冲区长度由 ``otherinfolen`` 给出。OtherInfo 的格式由调用者
	   定义。如果不使用 OtherInfo，``otherinfo`` 指针可以为 NULL。

    如果不支持该密钥类型，此函数返回 EOPNOTSUPP；如果找不到密钥，返回
    ENOKEY；如果调用者不可读取密钥，返回 EACCES。此外，当参数 ``kdf``
    非 NULL，且缓冲区长度或 OtherInfo 长度超过允许值时，返回 EMSGSIZE。


  * 限制密钥环链接::

	long keyctl(KEYCTL_RESTRICT_KEYRING, key_serial_t keyring,
		    const char *type, const char *restriction);

    现有密钥环可以按照某种限制方案检查密钥内容，从而限制继续链接其他密钥。

    ``keyring`` 是要施加限制的现有密钥环 ID。该密钥环可以为空，也可以已经
    链接了密钥。即使新限制会拒绝现有密钥，它们仍会保留在密钥环中。

    ``type`` 是已注册的密钥类型。

    ``restriction`` 是描述如何限制密钥链接的字符串。其格式随密钥类型而异，
    该字符串会传给所请求类型的 ``lookup_restriction()`` 函数。它可以指定
    限制方法和相关数据，例如签名验证或对密钥载荷的约束。如果所请求的密钥
    类型后来被注销，则注销后不能再向该密钥环添加密钥。

    要对密钥环施加限制，进程必须拥有属性修改权限，并且密钥环此前不得受限。

    受限密钥环的一种用途是使用非对称密钥类型验证 X.509 证书链或单个证书
    签名。适用于非对称密钥类型的具体限制参见
    Documentation/crypto/asymmetric-keys.rst。


  * 查询非对称密钥::

	long keyctl(KEYCTL_PKEY_QUERY,
		    key_serial_t key_id, unsigned long reserved,
		    const char *params,
		    struct keyctl_pkey_query *info);

    获取非对称密钥的信息。可以使用 ``params`` 参数查询特定算法和编码。
    该参数是一个由空格或制表符分隔的键值对字符串。目前支持的键包括
    ``enc`` 和 ``hash``。信息通过 ``keyctl_pkey_query`` 结构体返回::

	__u32	supported_ops;
	__u32	key_size;
	__u16	max_data_size;
	__u16	max_sig_size;
	__u16	max_enc_size;
	__u16	max_dec_size;
	__u32	__spare[10];

    ``supported_ops`` 包含一个标志位掩码，用来表示支持哪些操作。它由以下
    标志按位或而成::

	KEYCTL_SUPPORTS_{ENCRYPT,DECRYPT,SIGN,VERIFY}

    ``key_size`` 表示密钥的位数。

    ``max_*_size`` 分别表示待签名数据块、签名数据块、待加密数据块和待解密
    数据块的最大字节数。

    ``__spare[]`` 必须设置为 0。该字段留作将来传递解锁密钥所需的一个或
    多个口令。

    成功时返回 0。如果密钥不是非对称密钥，则返回 EOPNOTSUPP。


  * 使用非对称密钥加密、解密、签名或验证数据块::

	long keyctl(KEYCTL_PKEY_ENCRYPT,
		    const struct keyctl_pkey_params *params,
		    const char *info,
		    const void *in,
		    void *out);

	long keyctl(KEYCTL_PKEY_DECRYPT,
		    const struct keyctl_pkey_params *params,
		    const char *info,
		    const void *in,
		    void *out);

	long keyctl(KEYCTL_PKEY_SIGN,
		    const struct keyctl_pkey_params *params,
		    const char *info,
		    const void *in,
		    void *out);

	long keyctl(KEYCTL_PKEY_VERIFY,
		    const struct keyctl_pkey_params *params,
		    const char *info,
		    const void *in,
		    const void *in2);

    使用非对称密钥对数据块执行公钥密码操作。对于加密和验证，非对称密钥
    可能只需提供公钥部分；对于解密和签名，还需要私钥部分。

    ``params`` 指向的参数块包含若干整数值::

	__s32		key_id;
	__u32		in_len;
	__u32		out_len;
	__u32		in2_len;

    ``key_id`` 是要使用的非对称密钥 ID。``in_len`` 和 ``in2_len`` 表示
    ``in`` 和 ``in2`` 缓冲区中的数据量，``out_len`` 则按上述操作的需要
    表示 ``out`` 缓冲区的大小。

    对于给定操作，输入和输出缓冲区的用途如下::

	操作 ID			in,in_len	out,out_len	in2,in2_len
	=======================	===============	===============	===============
	KEYCTL_PKEY_ENCRYPT	原始数据	加密数据	-
	KEYCTL_PKEY_DECRYPT	加密数据	原始数据	-
	KEYCTL_PKEY_SIGN	原始数据	签名		-
	KEYCTL_PKEY_VERIFY	原始数据	-		签名

    ``info`` 是提供补充信息的键值对字符串，其中包括：

	``enc=<encoding>`` 加密数据块或签名数据块的编码。可以为 ``pkcs1``，
			表示 RSASSA-PKCS1-v1.5 或 RSAES-PKCS1-v1.5；
			也可以为 ``pss``，表示 RSASSA-PSS；或者为 ``oaep``，
			表示 RSAES-OAEP。如果省略该项或设为 ``raw``，则指定
			加密函数的原始输出。

	``hash=<algo>``	如果数据缓冲区包含哈希函数的输出，且编码中包含所用
			哈希函数的某种标识，则可在此指定哈希函数，例如
			``hash=sha256``。

    参数块中的 ``__spare[]`` 空间必须设置为 0。该空间的用途之一，是允许
    传递解锁密钥所需的口令。

    成功时，加密、解密和签名操作都返回写入输出缓冲区的数据量；验证成功时
    返回 0。


  * 监视密钥或密钥环的变化::

	long keyctl(KEYCTL_WATCH_KEY, key_serial_t key, int queue_fd,
		    const struct watch_notification_filter *filter);

    此调用会为指定密钥或密钥环设置或移除变化监视。

    ``key`` 是要监视的密钥 ID。

    ``queue_fd`` 是一个文件描述符，指向一条已打开的管道；该管道管理接收
    通知的缓冲区。

    ``filter`` 为 NULL 时表示移除监视，否则它是一个筛选器说明，用来指出
    需要从密钥接收哪些事件。

    更多信息参见 Documentation/core-api/watch_queue.rst。

    请注意，对于任意特定的 ``{ key, queue_fd }`` 组合，只能设置一个监视。

    通知记录如下::

	struct key_notification {
		struct watch_notification watch;
		__u32	key_id;
		__u32	aux;
	};

    其中 ``watch::type`` 为 ``WATCH_TYPE_KEY_NOTIFY``，``subtype`` 为以下值
    之一::

	NOTIFY_KEY_INSTANTIATED
	NOTIFY_KEY_UPDATED
	NOTIFY_KEY_LINKED
	NOTIFY_KEY_UNLINKED
	NOTIFY_KEY_CLEARED
	NOTIFY_KEY_REVOKED
	NOTIFY_KEY_INVALIDATED
	NOTIFY_KEY_SETATTR

    它们分别表示密钥被实例化或拒绝、密钥被更新、在密钥环中建立链接、从
    密钥环移除链接、密钥环被清空、密钥被撤销、密钥被置为失效，以及密钥的
    某个属性（用户、组、权限、超时、限制）发生变化。

    如果被监视的密钥被删除，则会发出一条基本 ``watch_notification``，其中
    ``type`` 设为 ``WATCH_TYPE_META``，``subtype`` 设为
    ``watch_meta_removal_notification``。监视点 ID 会写入 ``info`` 字段。

    需要通过启用以下配置来使用此功能：

	“提供密钥/密钥环变化通知”（KEY_NOTIFICATIONS）


内核服务
========

密钥管理的内核服务相当容易使用，可分为密钥和密钥类型两个方面。

处理密钥的过程比较直接。内核服务首先注册其密钥类型，然后搜索该类型的密钥。
只要仍需要密钥，就应保留它；不再需要时则应释放。对于文件系统或设备文件，
通常会在 ``open`` 调用期间搜索密钥，并在 ``close`` 时释放。两个不同用户打开
同一文件而引起密钥冲突时应如何处理，由文件系统作者解决。

要访问密钥管理器，必须包含以下头文件::

	<linux/key.h>

特定密钥类型应在 ``include/keys/`` 下提供用于访问该类型的头文件。例如，
``user`` 类型密钥使用::

	<keys/user-type.h>

请注意，可能遇到两种不同类型的密钥指针：

  * ``struct key *``

    它直接指向密钥结构体本身。密钥结构体至少按四字节对齐。

  * ``key_ref_t``

    它等价于 ``struct key *``，但如果调用者“持有”该密钥，最低有效位会被
    置位。这里的“持有”是指调用进程可以从自己的某个密钥环通过可搜索链接
    找到该密钥。以下三个函数用于处理这类引用::

	key_ref_t make_key_ref(const struct key *key, bool possession);

	struct key *key_ref_to_ptr(const key_ref_t key_ref);

	bool is_key_possessed(const key_ref_t key_ref);

    第一个函数根据密钥指针和持有信息（必须为 ``true`` 或 ``false``）构造
    密钥引用。

    第二个函数从引用中取得密钥指针，第三个函数取得持有标志。

访问密钥的载荷内容时，必须采取一定的预防措施，避免访问与修改之间发生竞争。
更多信息参见“访问载荷内容的注意事项”一节。

 * 要搜索密钥，调用::

	struct key *request_key(const struct key_type *type,
				const char *description,
				const char *callout_info);

   此函数用于请求一个密钥或密钥环，其描述按照密钥类型的
   ``match_preparse()`` 方法与指定描述相匹配。这允许进行近似匹配。如果
   ``callout_info`` 非 NULL，则会调用 ``/sbin/request-key``，尝试从用户空间
   获取密钥；此时 ``callout_info`` 会作为参数传给该程序。

   如果函数失败，会返回 ENOKEY、EKEYEXPIRED 或 EKEYREVOKED 错误。

   如果成功，密钥会附加到隐式取得的 request-key 密钥所用的默认密钥环；
   该密钥环由 KEYCTL_SET_REQKEY_KEYRING 设置。

   另见 Documentation/security/keys/request-key.rst。


 * 要在特定域中搜索密钥，调用::

	struct key *request_key_tag(const struct key_type *type,
				    const char *description,
				    struct key_tag *domain_tag,
				    const char *callout_info);

   此函数与 ``request_key()`` 相同，只是可以指定域标签，使搜索算法只匹配
   带有该标签的密钥。``domain_tag`` 可以为 NULL，表示一个与任何指定域都
   分离的全局域。


 * 要搜索密钥并向向上调用方传递辅助数据，调用::

	struct key *request_key_with_auxdata(const struct key_type *type,
					     const char *description,
					     struct key_tag *domain_tag,
					     const void *callout_info,
					     size_t callout_len,
					     void *aux);

   此函数与 ``request_key_tag()`` 相同，不同之处在于：如果存在
   ``key_type->request_key()`` 操作，辅助数据会传给它；如果给出了
   ``callout_info``，它是一个长度为 ``callout_len`` 的数据块（长度可以
   为 0）。


 * 要在 RCU 条件下搜索密钥，调用::

	struct key *request_key_rcu(const struct key_type *type,
				    const char *description,
				    struct key_tag *domain_tag);

   此函数类似于 ``request_key_tag()``，但不会检查正在构造的密钥；如果找不到
   匹配项，也不会向上调用用户空间来构造密钥。


 * 不再需要密钥时，应使用以下函数释放::

	void key_put(struct key *key);

   或::

	void key_ref_put(key_ref_t key_ref);

   这些函数可在中断上下文中调用。如果未设置 CONFIG_KEYS，则不会解析参数。


 * 可以调用以下函数之一，为密钥增加额外引用::

	struct key *__key_get(struct key *key);
	struct key *key_get(struct key *key);

   使用完以这种方式引用的密钥后，需要调用 ``key_put()`` 释放引用。函数会
   返回传入的密钥指针。

   对于 ``key_get()``，如果指针为 NULL 或未设置 CONFIG_KEYS，则不会解引用
   密钥，也不会增加引用计数。


 * 可以调用以下函数获取密钥的序列号::

	key_serial_t key_serial(struct key *key);

   如果 ``key`` 为 NULL 或未设置 CONFIG_KEYS，则返回 0（后一种情况下不会
   解析参数）。


 * 如果在搜索中找到的是密钥环，可使用以下函数继续搜索::

	key_ref_t keyring_search(key_ref_t keyring_ref,
				 const struct key_type *type,
				 const char *description,
				 bool recurse)

   此函数在指定的密钥环（``recurse == false``）或密钥环树
   （``recurse == true``）中搜索匹配的密钥。失败时返回 ENOKEY（使用
   IS_ERR/PTR_ERR 判断）。成功时，返回的密钥稍后需要释放。

   密钥环引用的持有属性用于通过权限掩码控制访问；成功时，该属性会传播到
   返回的密钥引用指针。


 * 可以使用以下函数创建密钥环::

	struct key *keyring_alloc(const char *description, uid_t uid, gid_t gid,
				  const struct cred *cred,
				  key_perm_t perm,
				  struct key_restriction *restrict_link,
				  unsigned long flags,
				  struct key *dest);

   此函数创建具有给定属性的密钥环并将其返回。如果 ``dest`` 非 NULL，新密钥
   环会链接到它所指向的密钥环。不会检查目标密钥环的权限。

   如果密钥环会使配额超限，则可能返回 EDQUOT（如果密钥环不应计入用户配额，
   可在 ``flags`` 中传入 KEY_ALLOC_NOT_IN_QUOTA）。也可能返回 ENOMEM。

   如果 ``restrict_link`` 非 NULL，它应指向一个结构体，其中包含每次尝试将
   密钥链接到新密钥环时调用的函数。该结构体还可以包含一个密钥指针和关联的
   密钥类型。此函数用于检查是否可以向密钥环添加密钥。如果给定密钥类型被
   注销，垃圾回收器会利用该密钥类型清理结构体中的函数指针或数据指针。内核
   中 ``key_create_or_update()`` 的调用者可以传入
   KEY_ALLOC_BYPASS_RESTRICTION，以跳过检查。一个使用示例是管理在内核启动时
   建立的密码密钥环，同时允许用户空间添加密钥，前提是这些密钥能够由内核
   已有的密钥验证。

   调用限制函数时，会向它传入要添加密钥的密钥环、密钥类型、待添加密钥的
   载荷，以及用于限制检查的数据。请注意，创建新密钥时，该函数在预解析载荷
   与实际创建密钥之间调用。函数应返回 0 允许链接，或返回错误拒绝链接。

   为方便使用，``restrict_link_reject`` 函数在这种情况下始终返回 -EPERM。


 * 要检查密钥的有效性，可以调用::

	int validate_key(struct key *key);

   此函数检查指定密钥是否已经到期或被撤销。如果密钥无效，则返回
   EKEYEXPIRED 或 EKEYREVOKED。如果密钥为 NULL 或未设置 CONFIG_KEYS，则
   返回 0（后一种情况下不会解析参数）。


 * 要注册密钥类型，应调用::

	int register_key_type(struct key_type *type);

   如果已经存在同名类型，则返回 EEXIST。


 * 要注销密钥类型，调用::

	void unregister_key_type(struct key_type *type);


在某些情况下，可能需要处理一组密钥。该设施提供了对密钥环类型的访问，以
管理这样的集合::

	struct key_type key_type_keyring;

它可以与 ``request_key()`` 等函数配合使用，在进程的密钥环中查找特定密钥环。
随后可以用 ``keyring_search()`` 搜索找到的密钥环。请注意，不能使用
``request_key()`` 搜索某个特定密钥环，因此以这种方式使用密钥环的作用有限。


访问载荷内容的注意事项
========================

最简单的载荷只是直接存储在 ``key->payload`` 中的数据。在这种情况下，访问
载荷时不需要使用 RCU 或锁。

更复杂的载荷内容必须单独分配，并将其指针放入 ``key->payload.data[]`` 数组。
必须选择下列方式之一访问数据：

  1) 不可修改的密钥类型。

     如果密钥类型没有修改方法，并且已知密钥已经实例化（未实例化的密钥无法
     被“找到”），则可以不使用任何锁来访问密钥载荷。

  2) 密钥的信号量。

     可以使用信号量管理对载荷的访问，并控制载荷指针。修改时必须持有写锁，
     普通访问则必须持有读锁。这种方式的缺点是访问者可能需要睡眠。

  3) RCU。

     如果尚未持有信号量，则必须使用 RCU；如果已经持有信号量，载荷内容不会
     在访问期间意外改变，因为修改密钥仍必须使用信号量进行串行化。密钥管理
     代码会为密钥类型处理这一点。

     不过，这意味着读取指针时要使用::

	rcu_read_lock() ... rcu_dereference() ... rcu_read_unlock()

     设置指针并在宽限期后释放旧内容时要使用::

	rcu_dereference() ... rcu_assign_pointer() ... call_rcu()

     请注意，只有密钥类型才能修改密钥载荷。

     此外，受 RCU 控制的载荷必须包含一个供 ``call_rcu()`` 使用的
     ``struct rcu_head``；如果载荷大小可变，还必须包含载荷长度。未持有密钥
     信号量时，不能认为 ``key->datalen`` 与刚解引用的载荷保持一致。

     请注意，``key->payload.data[0]`` 有一个标记为供 ``__rcu`` 使用的影子
     字段，名为 ``key->payload.rcu_data0``。以下访问器封装了对此元素的 RCU
     调用：

     a) 设置或更改第一个载荷指针::

		rcu_assign_keypointer(struct key *key, void *data);

     b) 在持有密钥信号量时读取第一个载荷指针::

		[const] void *dereference_key_locked([const] struct key *key);

	 请注意，返回值会继承密钥参数的 ``const`` 属性。如果静态分析认为未
	 持有锁，就会报错。

     c) 在持有 RCU 读锁时读取第一个载荷指针::

		const void *dereference_key_rcu(const struct key *key);


定义密钥类型
============

内核服务可能需要定义自己的密钥类型。例如，AFS 文件系统可能需要定义一种
Kerberos 5 票据密钥类型。为此，作者需填写一个 ``key_type`` 结构体，并向
系统注册。

实现密钥类型的源文件应包含以下头文件::

	<linux/key-type.h>

该结构体有多个字段，其中一些是必需的：

  * ``const char *name``

    密钥类型的名称。它用于将用户空间提供的密钥类型名称转换为指向该结构体
    的指针。


  * ``size_t def_datalen``

    此字段可选，用于给出计入配额的默认载荷数据长度。如果该密钥类型的载荷
    总是或几乎总是具有相同大小，这是一种更高效的处理方式。

    在实例化或更新期间，始终可以调用以下函数修改特定密钥的数据长度
    （以及配额）::

	int key_payload_reserve(struct key *key, size_t datalen);

    传入修改后的数据长度。如果不可行，则返回 EDQUOT 错误。


  * ``int (*vet_description)(const char *description);``

    此方法可选，用于审查密钥描述。如果密钥类型不接受该密钥描述，可以返回
    错误；否则应返回 0。


  * ``int (*preparse)(struct key_preparsed_payload *prep);``

    此方法可选，允许密钥类型在创建密钥（添加密钥）之前，或在取得密钥信号量
    （更新或实例化密钥）之前，尝试解析载荷。``prep`` 指向的结构体如下::

	struct key_preparsed_payload {
		char		*description;
		union key_payload payload;
		const void	*data;
		size_t		datalen;
		size_t		quotalen;
		time_t		expiry;
	};

    调用此方法前，调用者会用载荷数据块参数填写 ``data`` 和 ``datalen``；
    ``quotalen`` 会填入密钥类型的默认配额大小；``expiry`` 会设置为
    TIME_T_MAX；其余字段会被清零。

    如果能够根据载荷内容给出描述，应将其作为字符串附加到 ``description``
    字段。如果 ``add_key()`` 的调用者传入 NULL 或 ``""``，该字符串会用作
    密钥描述。

    此方法可以把任意内容附加到 ``payload``，这些内容只会继续传给
    ``instantiate()`` 或 ``update()`` 操作。如果设置了到期时间，并且密钥由
    此数据实例化，该时间会应用到密钥。

    成功时应返回 0，否则返回负错误码。


  * ``void (*free_preparse)(struct key_preparsed_payload *prep);``

    只有提供了 ``preparse()`` 方法时才需要此方法，否则不会使用。它负责清理
    ``preparse()`` 方法填入 ``key_preparsed_payload`` 结构体的
    ``description`` 和 ``payload`` 字段中的内容。只要 ``preparse()`` 成功
    返回，就总会调用此方法，即使 ``instantiate()`` 或 ``update()`` 成功。


  * ``int (*instantiate)(struct key *key, struct key_preparsed_payload *prep);``

    构造密钥时调用此方法，将载荷附加到密钥。所附加的载荷不必与传给此函数的
    数据有任何关联。

    ``prep->data`` 和 ``prep->datalen`` 字段定义原始载荷数据块。如果提供了
    ``preparse()``，其他字段也可能已经填写。

    如果附加到密钥的数据量与 ``keytype->def_datalen`` 中的大小不同，应调用
    ``key_payload_reserve()``。

    此方法在附加载荷时不必锁定密钥。``key->flags`` 中未设置
    KEY_FLAG_INSTANTIATED，因而其他任何代码都无法访问该密钥。

    此方法中可以安全地睡眠。

    ``generic_key_instantiate()`` 可用于简单地将数据从
    ``prep->payload.data[]`` 复制到 ``key->payload.data[]``，并以 RCU 安全
    的方式为第一个元素赋值。随后它会清空 ``prep->payload.data[]``，防止
    ``free_preparse`` 方法释放这些数据。


  * ``int (*update)(struct key *key, const void *data, size_t datalen);``

    如果此类型的密钥可以更新，就应提供该方法。它根据给定的数据块更新密钥
    载荷。

    ``prep->data`` 和 ``prep->datalen`` 字段定义原始载荷数据块。如果提供了
    ``preparse()``，其他字段也可能已经填写。

    如果数据长度可能发生变化，应在实际修改之前调用
    ``key_payload_reserve()``。请注意，如果调用成功，由于密钥已经改变，密钥
    类型就必须完成修改，因此必须事先完成所有内存分配。

    调用此方法前，密钥的信号量会被写锁定，但这只能阻止其他写入者；对密钥
    载荷的任何修改都必须在 RCU 条件下进行，并使用 ``call_rcu()`` 释放旧
    载荷。

    应在进行修改之前、完成所有内存分配及其他可能失败的函数调用之后，调用
    ``key_payload_reserve()``。

    此方法中可以安全地睡眠。


  * ``int (*match_preparse)(struct key_match_data *match_data);``

    此方法可选，在即将搜索密钥时调用。传入以下结构体::

	struct key_match_data {
		bool (*cmp)(const struct key *key,
			    const struct key_match_data *match_data);
		const void	*raw_data;
		void		*preparsed;
		unsigned	lookup_type;
	};

    进入方法时，``raw_data`` 指向调用者用于匹配密钥的条件，不应修改。
    ``(*cmp)()`` 指向默认匹配函数（它将描述与 ``raw_data`` 精确匹配），
    ``lookup_type`` 则设置为表示直接查找。

    可用的 ``lookup_type`` 值如下：

      * KEYRING_SEARCH_LOOKUP_DIRECT - 直接查找对类型和描述进行哈希，将搜索
        范围缩小到少量密钥。

      * KEYRING_SEARCH_LOOKUP_ITERATE - 迭代查找遍历密钥环中的所有密钥，
        直到找到匹配项。凡是不按密钥描述进行简单直接匹配的搜索，都必须使用
        此方式。

    此方法可以将 ``cmp`` 设置为它选择的函数，以执行其他形式的匹配；可以将
    ``lookup_type`` 设置为 KEYRING_SEARCH_LOOKUP_ITERATE；还可以在
    ``preparsed`` 指针中附加供 ``(*cmp)()`` 使用的内容。如果密钥匹配，
    ``(*cmp)()`` 应返回 ``true``，否则返回 ``false``。

    如果设置了 ``preparsed``，可能需要使用 ``match_free()`` 方法进行清理。

    成功时应返回 0，否则返回负错误码。

    此方法中允许睡眠，但由于调用 ``(*cmp)()`` 时会持有锁，该函数不能睡眠。

    如果没有提供 ``match_preparse()``，此类型的密钥会按描述精确匹配。


  * ``void (*match_free)(struct key_match_data *match_data);``

    此方法可选。如果提供，则在成功调用 ``match_preparse()`` 后，用于清理
    ``match_data->preparsed``。


  * ``void (*revoke)(struct key *key);``

    此方法可选，在密钥被撤销时调用，用于丢弃一部分载荷数据。调用者会写锁定
    密钥信号量。

    此方法中可以安全地睡眠，但应注意避免与密钥信号量发生死锁。


  * ``void (*destroy)(struct key *key);``

    此方法可选，在销毁密钥时调用，用于丢弃密钥的载荷数据。

    此方法访问载荷时不需要锁定密钥，此时可以认为密钥已不可访问。请注意，
    调用此函数前，密钥类型可能已经改变。

    此方法中不能安全地睡眠，因为调用者可能持有自旋锁。


  * ``void (*describe)(const struct key *key, struct seq_file *p);``

    此方法可选，在读取 ``/proc/keys`` 时调用，以文本形式概述密钥描述和载荷。

    调用此方法时会持有 RCU 读锁。如果需要访问载荷，应使用
    ``rcu_dereference()`` 读取载荷指针。不能认为 ``key->datalen`` 会与载荷
    内容始终保持一致。

    密钥描述不会改变，但密钥状态可能改变。

    此方法中不能安全地睡眠，因为调用者持有 RCU 读锁。


  * ``long (*read)(const struct key *key, char __user *buffer, size_t buflen);``

    此方法可选，由 KEYCTL_READ 调用，将密钥载荷转换为用户空间可以处理的
    数据块。理想情况下，该数据块的格式应与传给 ``instantiate`` 和 ``update``
    方法的格式相同。

    成功时，应返回本可生成的数据块大小，而不是实际复制的大小。

    调用此方法时，密钥信号量会被读锁定，以防密钥载荷发生变化。访问密钥载荷
    时不需要使用 RCU 锁。此方法中可以安全地睡眠，例如访问用户空间缓冲区时
    可能发生睡眠。


  * ``int (*request_key)(struct key_construction *cons, const char *op, void *aux);``

    此方法可选。如果提供，``request_key()`` 及相关函数会调用此函数来操作
    此类型的密钥，而不是向上调用 ``/sbin/request-key``。

    ``aux`` 参数与传给 ``request_key_async_with_auxdata()`` 等函数的参数
    相同；其他情况下为 NULL。还会传入待操作密钥的构造记录，以及操作类型
    （目前只有 ``create``）。

    此方法可以在向上调用完成之前返回，但无论实例化是否成功、是否发生错误，
    都必须调用以下函数来完成实例化过程::

	void complete_request_key(struct key_construction *cons, int error);

    成功时 ``error`` 参数应为 0，出错时应为负值。此操作会销毁构造记录，并
    撤销授权密钥。如果指定了错误，且正在构造的密钥尚未实例化，则会对其进行
    负实例化。

    如果此方法返回错误，该错误会返回给 ``request_key*()`` 的调用者。返回前
    必须调用 ``complete_request_key()``。

    正在构造的密钥和授权密钥可以在 ``cons`` 指向的 ``key_construction``
    结构体中找到：

      * ``struct key *key;``

        正在构造的密钥。

      * ``struct key *authkey;``

        授权密钥。


  * ``struct key_restriction *(*lookup_restriction)(const char *params);``

    此方法可选，用于允许用户空间配置密钥环限制。限制参数字符串（不含密钥
    类型名称）会传入此方法；该方法返回指向 ``key_restriction`` 结构体的
    指针，其中包含评估每次密钥链接操作所需的函数和数据。如果没有匹配项，
    则返回 -EINVAL。


  * ``asym_eds_op`` 和 ``asym_verify_signature``::

	int (*asym_eds_op)(struct kernel_pkey_params *params,
			  const void *in, void *out);
	int (*asym_verify_signature)(struct kernel_pkey_params *params,
				    const void *in, const void *in2);

    这些方法可选。如果提供，第一个方法允许使用密钥加密、解密或签名数据块，
    第二个方法允许使用密钥验证签名。

    在所有情况下，``params`` 参数块都提供以下信息::

	struct kernel_pkey_params {
		struct key	*key;
		const char	*encoding;
		const char	*hash_algo;
		char		*info;
		__u32		in_len;
		union {
			__u32	out_len;
			__u32	in2_len;
		};
		enum kernel_pkey_operation op : 8;
	};

    其中包括：要使用的密钥；表示所用编码的字符串（例如，对于 RSA 密钥，
    ``pkcs1`` 可以表示 RSASSA-PKCS1-v1.5 或 RSAES-PKCS1-v1.5 编码，``raw``
    表示无编码）；用于生成签名数据的哈希算法名称（如适用）；输入和输出
    （或第二输入）缓冲区的大小；以及要执行的操作 ID。

    对于给定的操作 ID，输入和输出缓冲区的用途如下::

	操作 ID			in,in_len	out,out_len	in2,in2_len
	=======================	===============	===============	===============
	kernel_pkey_encrypt	原始数据	加密数据	-
	kernel_pkey_decrypt	加密数据	原始数据	-
	kernel_pkey_sign	原始数据	签名		-
	kernel_pkey_verify	原始数据	-		签名

    ``asym_eds_op()`` 按照 ``params->op`` 的指定处理加密、解密和签名创建。
    请注意，调用 ``asym_verify_signature()`` 时也会设置 ``params->op``。

    加密和创建签名都从输入缓冲区取得原始数据，并在输出缓冲区中返回加密
    结果。如果设置了编码，可能会添加填充。创建签名时，根据编码的不同，
    所生成的填充可能需要标明摘要算法；其名称应在 ``hash_algo`` 中提供。

    解密从输入缓冲区取得加密数据，并在输出缓冲区中返回原始数据。如果设置了
    编码，会检查并移除填充。

    验证从输入缓冲区取得原始数据，从第二个输入缓冲区取得签名，并检查两者
    是否匹配。填充会得到验证。根据编码的不同，可能需要在 ``hash_algo`` 中
    指明用于生成原始数据的摘要算法。

    成功时，``asym_eds_op()`` 应返回写入输出缓冲区的字节数；
    ``asym_verify_signature()`` 应返回 0。

    可能返回多种错误，包括：操作不受支持时返回 EOPNOTSUPP；验证失败时返回
    EKEYREJECTED；所需密码算法不可用时返回 ENOPKG。


  * ``asym_query``::

	int (*asym_query)(const struct kernel_pkey_params *params,
			 struct kernel_pkey_query *info);

    此方法可选。如果提供，可以确定密钥中保存的公钥或非对称密钥的信息。

    参数块与 ``asym_eds_op()`` 等函数所用的相同，但不使用 ``in_len`` 和
    ``out_len``。应适当使用 ``encoding`` 和 ``hash_algo`` 字段缩减返回的
    缓冲区或数据大小。

    成功时会填写以下信息::

	struct kernel_pkey_query {
		__u32		supported_ops;
		__u32		key_size;
		__u16		max_data_size;
		__u16		max_sig_size;
		__u16		max_enc_size;
		__u16		max_dec_size;
	};

    ``supported_ops`` 字段包含一个位掩码，用来表示密钥支持的操作，包括加密
    数据块、解密数据块、签名数据块以及验证数据块的签名。为此定义了以下
    常量::

	KEYCTL_SUPPORTS_{ENCRYPT,DECRYPT,SIGN,VERIFY}

    ``key_size`` 字段是密钥的位数。``max_data_size`` 和 ``max_sig_size`` 是
    创建和验证签名时原始数据及签名的最大大小；``max_enc_size`` 和
    ``max_dec_size`` 是加密和解密时原始数据及加密数据的最大大小。
    ``max_*_size`` 字段以字节计。

    成功时返回 0。如果密钥不支持此操作，则返回 EOPNOTSUPP。


请求密钥回调服务
================

为了创建新密钥，内核会尝试执行以下命令行::

	/sbin/request-key create <key> <uid> <gid> \
		<threadring> <processring> <sessionring> <callout_info>

``<key>`` 是正在构造的密钥，三个密钥环是发起搜索的进程所拥有的进程密钥环。
之所以包含这些密钥环，有两个原因：

   1  某个密钥环中可能包含获取该密钥所需的认证令牌，例如 Kerberos 票据授予
      票据（Ticket-Granting Ticket）。

   2  新密钥很可能应缓存在这些密钥环之一。

此程序在尝试访问更多密钥之前，应将其 UID 和 GID 设置为指定值。随后，它可以
寻找特定于用户的进程，将请求转交给该进程（例如，KDE 桌面管理器可能将一个
路径存放在另一密钥中）。

该程序（或它调用的任何程序）应通过调用 KEYCTL_INSTANTIATE 或
KEYCTL_INSTANTIATE_IOV 完成密钥构造；这还允许它在返回前将密钥缓存到某个
密钥环中（很可能是会话密钥环）。也可以使用 KEYCTL_NEGATE 或 KEYCTL_REJECT
将密钥标记为负状态；这样同样可以将密钥缓存到某个密钥环中。

如果程序返回时密钥仍处于未构造状态，该密钥会被标记为负状态、添加到会话
密钥环，并向密钥请求者返回错误。

调用此服务的主体可以提供补充信息，该信息通过 ``<callout_info>`` 参数传递。
如果没有提供此类信息，则传入 ``-`` 作为该参数。


类似地，内核可能通过执行以下命令，尝试更新已经到期或即将到期的密钥::

	/sbin/request-key update <key> <uid> <gid> \
		<threadring> <processring> <sessionring>

在这种情况下，程序不必实际将密钥附加到密钥环；这些密钥环仅供参考。


垃圾回收
========

失效密钥（其类型已被移除）会由后台垃圾回收器自动从指向它们的密钥环解除
链接，并尽快删除。

同样，被撤销和已到期的密钥也会被垃圾回收，但要等到经过一定时间之后。该
时间以秒为单位，在以下文件中设置::

	/proc/sys/kernel/keys/gc_delay
