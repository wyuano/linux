.. SPDX-License-Identifier: GPL-2.0
.. include:: ../../disclaimer-zh_CN.rst

:Original: Documentation/security/keys/ecryptfs.rst

===========================
eCryptfs 文件系统的加密密钥
===========================

eCryptfs 是一种堆栈式（stacked）文件系统，它使用随机生成的文件
加密密钥（File Encryption Key，FEK）透明地加密和解密每个文件。

每个 FEK 随后还会由另一个密钥加密。这个用于加密 FEK 的密钥称为
FEKEK（File Encryption Key Encryption Key，即用于加密文件加密
密钥的密钥）。该操作既可以在内核空间中完成，也可以在用户空间中
由名为 ``ecryptfsd`` 的守护进程完成。在前一种情况下，内核
CryptoAPI 直接使用 FEKEK 加密 FEK；该 FEKEK 根据用户按提示输入的
口令派生得到。在后一种情况下，``ecryptfsd`` 借助外部库加密 FEK，
以支持公钥密码学、PKCS#11 和基于 TPM 的操作等其他机制。

eCryptfs 定义了一种名为认证令牌（authentication token）的数据
结构，用于保存解密 FEK 所需的信息。目前，认证令牌可以存储在
``user`` 类型的内核密钥中。``ecryptfs-utils`` 软件包提供的用户
空间工具 ``mount.ecryptfs`` 会将该密钥添加到用户的会话密钥环中。

随着新格式 ``ecryptfs`` 的引入，``encrypted`` 密钥类型得到了扩展，
以便与 eCryptfs 文件系统配合使用。采用这种新格式时，加密密钥中会
保存一个认证令牌。该令牌包含一个由内核随机生成、并受上级主密钥
保护的 FEKEK。

为防范已知明文攻击，通过 ``keyctl print`` 或 ``keyctl pipe`` 命令
获取的数据块不会包含完整的认证令牌。由于认证令牌的内容是已知的，
该数据块只包含加密后的 FEKEK。

使用加密密钥能为 eCryptfs 文件系统带来以下好处：管理员可以安全地
生成挂载所需的密钥；在系统启动时，待 ``trusted`` 密钥解封后，再向
eCryptfs 提供该挂载密钥，从而确保挂载操作在受控环境中进行。另一个
优点是，密钥只在内核层以明文形式存在，因此不会暴露于恶意软件的
威胁之下。

用法::

   keyctl add encrypted name "new ecryptfs key-type:master-key-name keylen" ring
   keyctl add encrypted name "load hex_blob" ring
   keyctl update keyid "update key-type:master-key-name"

其中::

	name:= '<16 hexadecimal characters>'
	key-type:= 'trusted' | 'user'
	keylen:= 64

``name`` 由 16 个十六进制字符组成；``key-type`` 可以是 ``trusted``
或 ``user``；``keylen`` 固定为 64。

在 eCryptfs 文件系统中使用加密密钥的示例：

创建一个名为 ``1000100010001000``、长度为 64 字节、格式为
``ecryptfs`` 的加密密钥，并使用先前加载的用户密钥 ``test`` 保存它::

    $ keyctl add encrypted 1000100010001000 "new ecryptfs user:test 64" @u
    19184530

    $ keyctl print 19184530
    ecryptfs user:test 64 490045d4bfe48c99f0d465fbbbb79e7500da954178e2de0697
    dd85091f5450a0511219e9f7cd70dcd498038181466f78ac8d4c19504fcc72402bfc41c2
    f253a41b7507ccaa4b2b03fff19a69d1cc0b16e71746473f023a95488b6edfd86f7fdd40
    9d292e4bacded1258880122dd553a661

    $ keyctl pipe 19184530 > ecryptfs.blob

使用已创建的加密密钥 ``1000100010001000``，将一个 eCryptfs 文件系统
挂载到 ``/secret`` 目录::

    $ mount -i -t ecryptfs -oecryptfs_sig=1000100010001000,\
      ecryptfs_cipher=aes,ecryptfs_key_bytes=32 /secret /secret
