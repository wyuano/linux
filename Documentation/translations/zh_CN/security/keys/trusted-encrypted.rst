.. SPDX-License-Identifier: GPL-2.0
.. include:: ../../disclaimer-zh_CN.rst

:Original: Documentation/security/keys/trusted-encrypted.rst

==================
可信密钥和加密密钥
==================

可信密钥（Trusted Keys）和加密密钥（Encrypted Keys）是内核密钥环服务中的
两种密钥类型。两者均为长度可变的对称密钥，密钥都在内核中创建；用户空间只能
查看、存储和加载加密后的密钥数据块。可信密钥依赖信任源提供额外保护，加密密钥
则可用于任何系统。为了方便使用，面向用户空间的数据块均以 ASCII 十六进制形式
显示和加载，并接受完整性校验。

作为受保护密钥的可信密钥
========================

将密钥以可信密钥形式保存在内核密钥环中时，需要区分：

- 密钥数据块（key blob）：供用户空间存储、加载和查看的加密密钥数据。
- 密钥数据（key data）：系统内存中的明文密钥，仅供内核空间使用。

尽管用户空间无法获取明文密钥数据，内核空间使用时，明文仍会出现在系统内存中。
若内核遭到入侵，或攻击者通过侧信道读取系统内存，密钥仍可能泄露。

为了保护内核空间中的密钥，引入“受保护密钥”（protected keys）概念，作为
额外的保护层。受保护密钥的密钥数据使用密钥加密密钥（Key Encryption Key，
KEK）加密，并在信任源边界内解密。明文密钥绝不会暴露在外部系统内存中。因此，
任何使用受保护密钥执行的密码操作，都只能由生成密钥数据块的信任源完成。

因此，即使受保护密钥的数据块泄露，攻击者也无法直接利用其中的密钥数据。

当可信密钥作为受保护密钥使用时，信任源应能生成：

- 供用户空间加载、存储和查看的密钥数据块。

信任源
======

信任源为可信密钥提供安全基础。本节列出当前支持的信任源及其安全注意事项。
一个信任源是否足够安全，取决于其实现的强度和正确性，也取决于具体用例的威胁
环境。内核既不了解所处环境，也没有衡量信任程度的指标，因此应由可信密钥的
使用者判断信任源是否足够安全。

  * 存储信任根

    (1) TPM（可信平台模块：硬件设备）

        以永不离开 TPM 的存储根密钥（Storage Root Key，SRK）为根。TPM
        提供密码操作，以建立存储信任根。

    (2) TEE（可信执行环境：基于 Arm TrustZone 的 OP-TEE）

        以硬件唯一密钥（Hardware Unique Key，HUK）为根。该密钥通常烧录
        在片上熔丝中，仅 TEE 可以访问。

    (3) CAAM（密码加速与保障模块：NXP SoC 上的 IP）

        启用高保障启动（High Assurance Boot，HAB）且 CAAM 处于安全模式
        时，以 OTPMK 为信任根。OTPMK 是制造时为每个 SoC 随机生成并熔入其中、
        永不公开的 256 位密钥。否则会改用一个通用的固定测试密钥。

    (4) DCP（数据协处理器：多种 i.MX SoC 的密码加速器）

        以通常烧录在片上熔丝中、只能由 DCP 加密引擎访问的一次性可编程密钥
        （OTP）为根。DCP 提供两个可用作信任根的密钥：OTP 密钥和 UNIQUE
        密钥。默认使用 UNIQUE 密钥，也可通过模块参数 ``dcp_use_otp_key``
        选择 OTP 密钥。

    (5) PKWM（PowerVM 密钥封装模块：IBM PowerVM + Platform KeyStore）

        以每个 LPAR 独有的密钥为根；该密钥由系统范围内随机生成的 LPAR 根
        密钥派生。运行时，每个 LPAR 的密钥和 LPAR 根密钥都保存在虚拟机
        监控器管理的安全内存中；LPAR 根密钥还会持久保存在处理器 SEEPROM、
        经虚拟机监控器加密的 NVRAM 等安全位置。

  * 执行隔离

    (1) TPM

        在隔离执行环境中运行固定的一组操作。

    (2) TEE

        在通过安全启动或可信启动过程验证的隔离执行环境中，运行可定制的一组
        操作。

    (3) CAAM

        在隔离执行环境中运行固定的一组操作。

    (4) DCP

        在隔离执行环境中运行固定的一组密码操作。这里只执行基本的数据块密钥
        加密；实际的密钥密封和解封在主处理器或内核空间中完成。

    (5) PKWM（PowerVM 密钥封装模块：IBM PowerVM + Platform KeyStore）

        在片上硬件密码加速单元 NX 中执行一组固定的密码操作。用于封装和解封的
        密钥由 PowerVM Platform KeyStore 管理：一份隔离副本保存在虚拟机
        监控器的安全内存中，一份持久副本保存在经虚拟机监控器加密的 NVRAM 中。

  * 可选绑定到平台完整性状态

    (1) TPM

        密钥可以选择密封到指定的 PCR（完整性度量）值。只有 PCR 和数据块的
        完整性验证均匹配时，TPM 才会解封密钥。已加载的可信密钥可以使用新的
        （未来的）PCR 值更新，因此在更新内核和 initramfs 等情况下，可以轻松
        将密钥迁移到新的 PCR 值。同一个密钥可以在不同 PCR 值下保存多个数据
        块，因而能方便地支持多次启动。

    (2) TEE

        依赖安全启动或可信启动过程保障平台完整性，还可扩展使用基于 TEE 的
        度量启动过程。

    (3) CAAM

        依赖 NXP SoC 的高保障启动（HAB）机制保障平台完整性。

    (4) DCP

        依赖安全启动或可信启动过程（供应商称之为 HAB）保障平台完整性。

    (5) PKWM（PowerVM 密钥封装模块：IBM PowerVM + Platform KeyStore）

        依赖 IBM Power 系统的安全启动和可信启动过程保障平台完整性。

  * 接口和 API

    (1) TPM

        TPM 具有文档完备的标准化接口和 API。

    (2) TEE

        TEE 具有文档完备的标准化客户端接口和 API。更多详情请参阅
        ``Documentation/driver-api/tee.rst``。

    (3) CAAM

        接口由芯片供应商定义。

    (4) DCP

        供应商专用 API，作为 ``drivers/crypto/mxs-dcp.c`` 中 DCP 密码驱动
        的一部分实现。

    (5) PKWM（PowerVM 密钥封装模块：IBM PowerVM + Platform KeyStore）

        Platform KeyStore 在 PAPR 文档中提供了完备的接口说明。请参阅
        ``Documentation/arch/powerpc/papr_hcalls.rst``。

  * 威胁模型

    使用特定信任源保护与安全相关的数据时，必须评估该信任源对给定用途的强度
    和适用性。


密钥生成
========

可信密钥
--------

新密钥由随机数创建，并使用存储密钥层次结构中的子密钥进行加密和解密。信任源
内部必须使用强访问控制策略保护对子密钥的加密和解密。所用随机数生成器随选定
的信任源而异：

  * TPM：基于硬件设备的 RNG

    密钥在 TPM 内生成。随机数的强度可能因设备制造商而异。

  * TEE：基于 Arm TrustZone 的 OP-TEE RNG

    RNG 可按平台需要定制。它既可以直接输出平台专用硬件 RNG 的结果，也可以
    使用由多个熵源播种、基于软件的 Fortuna CSPRNG。

  * CAAM：内核 RNG

    使用常规内核随机数生成器。要使用 CAAM HWRNG 为其播种，请启用
    ``CRYPTO_DEV_FSL_CAAM_RNG_API`` 并确保设备已被探测。

  * DCP（数据协处理器：多种 i.MX SoC 的密码加速器）

    DCP 硬件设备本身不提供专用 RNG 接口，因此使用内核默认 RNG。具有 DCP
    的 SoC（例如 i.MX6ULL）确实提供独立于 DCP 的专用硬件 RNG，可以启用它
    来支持内核 RNG。

  * PKWM（PowerVM 密钥封装模块：IBM PowerVM + Platform KeyStore）

    使用常规内核随机数生成器生成密钥。

用户可以在内核命令行指定 ``trusted.rng=kernel``，强制以内核随机数池替代
原本使用的 RNG。

加密密钥
--------

加密密钥不依赖信任源，并且因为使用 AES 加密和解密而速度更快。新密钥可以由
内核生成的随机数或用户提供的已解密数据创建，并使用指定的“主”密钥进行加密和
解密。“主”密钥可以是可信密钥类型或用户密钥类型。加密密钥的主要缺点是：如果
它们不以可信密钥为根，其安全性不会高于用于加密它们的用户密钥。因此，应以尽
可能安全的方式加载主用户密钥，最好在启动早期完成。


用法
====

可信密钥用法：TPM
-----------------

TPM 1.2：默认情况下，可信密钥密封在 SRK 下，SRK 使用默认授权值（20 个值为
0 的字节）。可以在取得所有权时使用 TrouSerS 工具进行设置：
``tpm_takeownership -u -z``。

TPM 2.0：用户必须先创建一个存储密钥并将其持久化，使该密钥在重启后仍可用。
可以使用以下命令完成。

使用 IBM TSS 2 栈::

  #> tsscreateprimary -hi o -st
  Handle 80000000
  #> tssevictcontrol -hi o -ho 80000000 -hp 81000001

或使用 Intel TSS 2 栈::

  #> tpm2_createprimary --hierarchy o -G rsa2048 -c key.ctxt
  [...]
  #> tpm2_evictcontrol -c key.ctxt 0x81000001
  persistentHandle: 0x81000001

用法::

    keyctl add trusted name "new keylen [options]" ring
    keyctl add trusted name "load hex_blob [pcrlock=pcrnum]" ring
    keyctl update key "update [options]"
    keyctl print keyid

    选项：
       keyhandle=    密封密钥句柄的 ASCII 十六进制值
                     TPM 1.2：默认为 0x40000000（SRK）
                     TPM 2.0：无默认值，每次都必须指定
       keyauth=      密封密钥的授权值，采用 ASCII 十六进制形式；
                     默认为 40 个 ASCII 字符 0
       blobauth=     密封数据的授权值，采用 ASCII 十六进制形式；
                     默认为 40 个 ASCII 字符 0
       pcrinfo=      PCR_INFO 或 PCR_INFO_LONG 的 ASCII 十六进制值；无默认值
       pcrlock=      要扩展以“锁定”数据块的 PCR 编号
       migratable=   0 或 1，表示是否允许用新的 PCR 值重新密封；
                     默认为 1，即允许重新密封
       hash=         哈希算法名称；TPM 1.x 只允许 sha1，TPM 2.x 允许
                     sha1、sha256、sha384、sha512 和 sm3-256
       policydigest= 授权策略摘要；须使用 hash= 指定的算法计算
       policyhandle= 授权策略会话的句柄；该会话须定义与密封密钥时
                     相同的策略，并使用相同的哈希算法

``keyctl print`` 返回密封密钥的 ASCII 十六进制副本，其格式为标准
TPM_STORED_DATA。新密钥的密钥长度始终以字节为单位。可信密钥可以为
32--128 字节（256--1024 位）；上限是为了使其连同所有必需的结构和填充一起
容纳在 2048 位 SRK（RSA）密钥长度内。

可信密钥用法：TEE
-----------------

用法::

    keyctl add trusted name "new keylen" ring
    keyctl add trusted name "load hex_blob" ring
    keyctl print keyid

``keyctl print`` 返回密封密钥的 ASCII 十六进制副本，其格式取决于具体 TEE
设备实现。新密钥的密钥长度始终以字节为单位。可信密钥可以为 32--128 字节
（256--1024 位）。

可信密钥用法：CAAM
------------------

可信密钥用法::

    keyctl add trusted name "new keylen" ring
    keyctl add trusted name "load hex_blob" ring
    keyctl print keyid

``keyctl print`` 返回密封密钥的 ASCII 十六进制副本，其格式为 CAAM 专用格式。
新密钥的密钥长度始终以字节为单位。可信密钥可以为 32--128 字节
（256--1024 位）。

可信密钥作为受保护密钥的用法::

    keyctl add trusted name "new keylen pk [options]" ring
    keyctl add trusted name "load hex_blob [options]" ring
    keyctl print keyid

    其中，pk 指示信任源生成受保护密钥。

    选项：
       key_enc_algo =      CAAM 支持 ECB(2) 和 CCM(1) 加密算法

``keyctl print`` 返回密封密钥的 ASCII 十六进制副本，其格式为 CAAM 专用格式。
新密钥的密钥长度始终以字节为单位。可信密钥可以为 32--128 字节
（256--1024 位）。

可信密钥用法：DCP
-----------------

用法::

    keyctl add trusted name "new keylen" ring
    keyctl add trusted name "load hex_blob" ring
    keyctl print keyid

``keyctl print`` 返回密封密钥的 ASCII 十六进制副本，其格式取决于此 DCP
密钥数据块实现。新密钥的密钥长度始终以字节为单位。可信密钥可以为
32--128 字节（256--1024 位）。

可信密钥用法：PKWM
------------------

用法::

    keyctl add trusted name "new keylen [options]" ring
    keyctl add trusted name "load hex_blob" ring
    keyctl print keyid

    选项：
       wrap_flags=   安全策略要求的 ASCII 十六进制值
                     0x00：不要求安全启动（默认）
                     0x01：要求安全启动处于审计或强制模式
                     0x02：要求安全启动处于强制模式

``keyctl print`` 返回密封密钥的 ASCII 十六进制副本，其格式取决于 PKWM
密钥数据块实现。新密钥的密钥长度始终以字节为单位。可信密钥可以为
32--128 字节（256--1024 位）。

加密密钥用法
------------

加密密钥的已解密部分既可以包含简单的对称密钥，也可以包含更复杂的结构。复杂
结构的格式由应用程序定义，并通过 ``format`` 标识。

用法::

    keyctl add encrypted name "new [format] key-type:master-key-name keylen"
        ring
    keyctl add encrypted name "new [format] key-type:master-key-name keylen
        decrypted-data" ring
    keyctl add encrypted name "load hex_blob" ring
    keyctl update keyid "update key-type:master-key-name"

其中::

	format:= 'default | ecryptfs | enc32'
	key-type:= 'trusted' | 'user'

可信密钥和加密密钥的使用示例
----------------------------

创建并保存一个名为 ``kmk``、长度为 32 字节的可信密钥。

注意：使用 TPM 2.0 和句柄为 0x81000001 的持久密钥时，应在引号内的语句后
附加 ``keyhandle=0x81000001``，例如
``new 32 keyhandle=0x81000001``。

::

    $ keyctl add trusted kmk "new 32" @u
    440502848

    $ keyctl show
    Session Keyring
           -3 --alswrv    500   500  keyring: _ses
     97833714 --alswrv    500    -1   \_ keyring: _uid.500
    440502848 --alswrv    500   500       \_ trusted: kmk

    $ keyctl print 440502848
    0101000000000000000001005d01b7e3f4a6be5709930f3b70a743cbb42e0cc95e18e915
    3f60da455bbf1144ad12e4f92b452f966929f6105fd29ca28e4d4d5a031d068478bacb0b
    27351119f822911b0a11ba3d3498ba6a32e50dac7f32894dd890eb9ad578e4e292c83722
    a52e56a097e6a68b3f56f7a52ece0cdccba1eb62cad7d817f6dc58898b3ac15f36026fec
    d568bd4a706cb60bb37be6d8f1240661199d640b66fb0fe3b079f97f450b9ef9c22c6d5d
    dd379f0facd1cd020281dfa3c70ba21a3fa6fc2471dc6d13ecf8298b946f65345faa5ef0
    f1f8fff03ad0acb083725535636addb08d73dedb9832da198081e5deae84bfaf0409c22b
    e4a8aea2b607ec96931e6f4d4fe563ba

    $ keyctl pipe 440502848 > kmk.blob

从保存的数据块加载可信密钥::

    $ keyctl add trusted kmk "load `cat kmk.blob`" @u
    268728824

    $ keyctl print 268728824
    0101000000000000000001005d01b7e3f4a6be5709930f3b70a743cbb42e0cc95e18e915
    3f60da455bbf1144ad12e4f92b452f966929f6105fd29ca28e4d4d5a031d068478bacb0b
    27351119f822911b0a11ba3d3498ba6a32e50dac7f32894dd890eb9ad578e4e292c83722
    a52e56a097e6a68b3f56f7a52ece0cdccba1eb62cad7d817f6dc58898b3ac15f36026fec
    d568bd4a706cb60bb37be6d8f1240661199d640b66fb0fe3b079f97f450b9ef9c22c6d5d
    dd379f0facd1cd020281dfa3c70ba21a3fa6fc2471dc6d13ecf8298b946f65345faa5ef0
    f1f8fff03ad0acb083725535636addb08d73dedb9832da198081e5deae84bfaf0409c22b
    e4a8aea2b607ec96931e6f4d4fe563ba

创建并保存一个名为 ``kmk``、长度为 32 字节、作为受保护密钥的可信密钥。

::

    $ keyctl add trusted kmk "new 32 pk key_enc_algo=1" @u
    440502848

    $ keyctl show
    Session Keyring
           -3 --alswrv    500   500  keyring: _ses
     97833714 --alswrv    500    -1   \_ keyring: _uid.500
    440502848 --alswrv    500   500       \_ trusted: kmk

    $ keyctl print 440502848
    0101000000000000000001005d01b7e3f4a6be5709930f3b70a743cbb42e0cc95e18e915
    3f60da455bbf1144ad12e4f92b452f966929f6105fd29ca28e4d4d5a031d068478bacb0b
    27351119f822911b0a11ba3d3498ba6a32e50dac7f32894dd890eb9ad578e4e292c83722
    a52e56a097e6a68b3f56f7a52ece0cdccba1eb62cad7d817f6dc58898b3ac15f36026fec
    d568bd4a706cb60bb37be6d8f1240661199d640b66fb0fe3b079f97f450b9ef9c22c6d5d
    dd379f0facd1cd020281dfa3c70ba21a3fa6fc2471dc6d13ecf8298b946f65345faa5ef0
    f1f8fff03ad0acb083725535636addb08d73dedb9832da198081e5deae84bfaf0409c22b
    e4a8aea2b607ec96931e6f4d4fe563ba

    $ keyctl pipe 440502848 > kmk.blob

从保存的数据块加载可信密钥::

    $ keyctl add trusted kmk "load `cat kmk.blob` key_enc_algo=1" @u
    268728824

    $ keyctl print 268728824
    0101000000000000000001005d01b7e3f4a6be5709930f3b70a743cbb42e0cc95e18e915
    3f60da455bbf1144ad12e4f92b452f966929f6105fd29ca28e4d4d5a031d068478bacb0b
    27351119f822911b0a11ba3d3498ba6a32e50dac7f32894dd890eb9ad578e4e292c83722
    a52e56a097e6a68b3f56f7a52ece0cdccba1eb62cad7d817f6dc58898b3ac15f36026fec
    d568bd4a706cb60bb37be6d8f1240661199d640b66fb0fe3b079f97f450b9ef9c22c6d5d
    dd379f0facd1cd020281dfa3c70ba21a3fa6fc2471dc6d13ecf8298b946f65345faa5ef0
    f1f8fff03ad0acb083725535636addb08d73dedb9832da198081e5deae84bfaf0409c22b
    e4a8aea2b607ec96931e6f4d4fe563ba

在新的 PCR 值下重新密封（TPM 专用）可信密钥::

    $ keyctl update 268728824 "update pcrinfo=`cat pcr.blob`"
    $ keyctl print 268728824
    010100000000002c0002800093c35a09b70fff26e7a98ae786c641e678ec6ffb6b46d805
    77c8a6377aed9d3219c6dfec4b23ffe3000001005d37d472ac8a44023fbb3d18583a4f73
    d3a076c0858f6f1dcaa39ea0f119911ff03f5406df4f7f27f41da8d7194f45c9f4e00f2e
    df449f266253aa3f52e55c53de147773e00f0f9aca86c64d94c95382265968c354c5eab4
    9638c5ae99c89de1e0997242edfb0b501744e11ff9762dfd951cffd93227cc513384e7e6
    e782c29435c7ec2edafaa2f4c1fe6e7a781b59549ff5296371b42133777dcc5b8b971610
    94bc67ede19e43ddb9dc2baacad374a36feaf0314d700af0a65c164b7082401740e489c9
    7ef6a24defe4846104209bf0c3eced7fa1a672ed5b125fc9d8cd88b476a658a4434644ef
    df8ae9a178e9f83ba9f08d10fa47e4226b98b0702f06b3b8


可信密钥的最初使用者是 EVM；EVM 在启动时需要一个高质量对称密钥，以 HMAC
保护文件元数据。使用可信密钥可以有力保证 EVM 密钥没有因用户层问题而失陷；
当它密封到平台完整性状态时，还能抵御启动攻击和离线攻击。使用上述可信密钥
``kmk`` 创建并保存加密密钥 ``evm``：

选项 1：省略 ``format``::

    $ keyctl add encrypted evm "new trusted:kmk 32" @u
    159771175

选项 2：将 ``format`` 显式定义为 ``default``::

    $ keyctl add encrypted evm "new default trusted:kmk 32" @u
    159771175

    $ keyctl print 159771175
    default trusted:kmk 32 2375725ad57798846a9bbd240de8906f006e66c03af53b1b3
    82dbbc55be2a44616e4959430436dc4f2a7a9659aa60bb4652aeb2120f149ed197c564e0
    24717c64 5972dcb82ab2dde83376d82b2e3c09ffc

    $ keyctl pipe 159771175 > evm.blob

从保存的数据块加载加密密钥 ``evm``::

    $ keyctl add encrypted evm "load `cat evm.blob`" @u
    831684262

    $ keyctl print 831684262
    default trusted:kmk 32 2375725ad57798846a9bbd240de8906f006e66c03af53b1b3
    82dbbc55be2a44616e4959430436dc4f2a7a9659aa60bb4652aeb2120f149ed197c564e0
    24717c64 5972dcb82ab2dde83376d82b2e3c09ffc

使用用户提供的已解密数据实例化加密密钥 ``evm``::

    $ evmkey=$(dd if=/dev/urandom bs=1 count=32 | xxd -c32 -p)
    $ keyctl add encrypted evm "new default user:kmk 32 $evmkey" @u
    794890253

    $ keyctl print 794890253
    default user:kmk 32 2375725ad57798846a9bbd240de8906f006e66c03af53b1b382d
    bbc55be2a44616e4959430436dc4f2a7a9659aa60bb4652aeb2120f149ed197c564e0247
    17c64 5972dcb82ab2dde83376d82b2e3c09ffc

可信密钥和加密密钥预计还可用于磁盘和文件加密等场景。特别是，为了使用加密
密钥挂载 eCryptfs 文件系统，已经定义了新的 ``ecryptfs`` 格式。更多用法详情
请参阅 ``Documentation/security/keys/ecryptfs.rst``。

另一个新格式 ``enc32`` 用于支持负载大小为 32 字节的加密密钥。它最初用于
nvdimm 安全，也可能扩展到其他需要 32 字节负载的用途。


TPM 2.0 ASN.1 密钥格式
----------------------

TPM 2.0 ASN.1 密钥格式经过设计，即使以二进制形式也易于识别（修复了 TPM 1.2
ASN.1 格式中遇到的问题），并可扩展以支持可导入密钥和策略等新增功能::

    TPMKey ::= SEQUENCE {
        type		OBJECT IDENTIFIER
        emptyAuth	[0] EXPLICIT BOOLEAN OPTIONAL
        parent		INTEGER
        pubkey		OCTET STRING
        privkey		OCTET STRING
    }

``type`` 即使在二进制形式下也能区分密钥，因为该 OID 由 TCG 指定为唯一值，
会在密钥的偏移量 3 处形成可识别的二进制模式。目前可用的 OID 为::

    2.23.133.10.1.3 TPM 可加载密钥：非对称密钥，通常为 RSA2048 或椭圆
                    曲线密钥，可通过 TPM2_Load() 操作加载。

    2.23.133.10.1.4 TPM 可导入密钥：非对称密钥，通常为 RSA2048 或椭圆
                    曲线密钥，可通过 TPM2_Import() 操作导入。

    2.23.133.10.1.5 TPM 密封数据：由 TPM 密封的不超过 128 字节的数据，
                    通常表示对称密钥，使用前必须先解封。

可信密钥代码只使用 TPM 密封数据对应的 OID。

如果密钥采用众所周知的空授权值 ``""``，则 ``emptyAuth`` 为 true。如果它为
false 或不存在，则密钥需要显式的授权短语。大多数用户空间使用者据此决定是否
提示输入密码。

``parent`` 表示父密钥句柄，可以位于 0x81 MSO 空间，例如 RSA 主存储密钥的
0x81000001。用户空间程序还支持指定 0x40 MSO 空间中的主句柄。在这种情况下，
系统会使用 TCG 定义的模板即时生成椭圆曲线版本的主密钥，将其放入易失对象，
并用作父密钥。当前内核代码只支持 0x81 MSO 形式。

``pubkey`` 是 TPM2B_PRIVATE 的二进制表示，不包含起始的 TPM2B 头；该头可
根据 ASN.1 八位字节字符串的长度重建。

``privkey`` 是 TPM2B_PUBLIC 的二进制表示，不包含起始的 TPM2B 头；该头可
根据 ASN.1 八位字节字符串的长度重建。

DCP 数据块格式
--------------

数据协处理器（DCP）只能通过其 AES 加密引擎使用与硬件绑定的密钥，无法直接
密封或解封密钥。为了将 DCP 用作信任源，内核定义了一种数据块格式，使用
与硬件绑定的密钥来保护数据块中存储的密封密钥。

每次使用 DCP 创建可信密钥时，内核都会随机生成一个 128 位的数据块加密密钥
（BEK）和一个 128 位的随机数（nonce），并用二者以 AES-128-GCM 模式加密
可信密钥的负载。

DCP 的 AES 加密引擎使用与硬件绑定的密钥，以 AES-128-ECB 模式加密 BEK。
数据块的布局由 ``struct dcp_blob_fmt`` 定义：

.. literalinclude:: ../../../../../security/keys/trusted-keys/trusted_dcp.c
   :language: c
   :start-at: struct dcp_blob_fmt {
   :end-at: } __packed;

``fmt_version``
    格式版本，当前为 1。

``blob_key``
    用设备的 OTP 或 UNIQUE 密钥加密后的 BEK。

``nonce``
    加密负载时使用的随机数。

``payload_len``
    负载明文的长度。

``payload``
    用 BEK 加密后的负载，末尾附有长度为 ``DCP_BLOB_AUTHLEN`` 字节的
    GCM 认证标签。

数据块的总长度为
``sizeof(struct dcp_blob_fmt) + payload_len + DCP_BLOB_AUTHLEN``。
