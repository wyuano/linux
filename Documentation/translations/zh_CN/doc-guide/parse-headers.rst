.. SPDX-License-Identifier: GPL-2.0

.. include:: ../disclaimer-zh_CN.rst

:Original: Documentation/doc-guide/parse-headers.rst

=====================
包含用户空间API头文件
=====================

有时，为了描述用户空间API并在代码和文档之间生成交叉引用，需要包含头文件和示例
C代码。为用户空间API文件添加交叉引用还有一个好处：如果在文档中找不到相应符号，
Sphinx将生成警告。这有助于保持用户空间API文档与内核更改同步。
使用\ :ref:`parse-headers.py <parse_headers_zh>`\ 可以生成这类交叉引用。
构建文档时，``kernel-include``\ 指令启用\ ``:generate-cross-refs:``\ 选项后，
也会使用同一个解析器。内核源码中的用法示例见
``Documentation/userspace-api/media/cec/cec-header.rst``。

.. _parse_headers_zh:

tools/docs/parse-headers.py
---------------------------

脚本名称
~~~~~~~~

``parse-headers.py``\ 解析C文件中的函数、结构体、枚举和宏定义，
为Sphinx文档生成交叉引用。

用法概要
~~~~~~~~

::

    tools/docs/parse-headers.py [-h] [-d] [-t] FILE_IN FILE_OUT [FILE_RULES]

``FILE_IN``\ 是输入的C文件（下文称<C文件>），
``FILE_OUT``\ 是生成的RST文件（下文称<输出文件>），
``FILE_RULES``\ 是可选的例外规则文件（下文称<例外文件>）。

选项
~~~~

``-h``、``--help``
    显示帮助信息并退出。

``-d``、``--debug``
    提高调试输出的详细程度。可重复使用。

``-t``、``--toc``
    在RST文件中生成目录表，而不是逐字文本块。

说明
~~~~

通过C头文件或源文件（<C文件>）中为描述API的文档编写的带交叉引用的 ..预格式化
文本 块将文件转换成重构文本（RST）。它接受一个可选的<例外文件>，其中描述了
哪些元素将被忽略或指向非默认引用。

输出被写入到<输出文件>。

它能够识别定义、函数、结构体、typedef、枚举和枚举符号，并为它们创建交叉引用。
它还能够区分用于指定Linux ioctl的 ``#define`` 。

<例外文件>支持三种语句：``ignore``、``replace``\ 和\ ``namespace``。

ignore标记的语法为：


ignore \ **type**\  \ **name**\

The \ **ignore**\  意味着它不会为类型为 \ **type**\ 的 \ **name**\ 符号生成
交叉引用。


replace标记的语法为：


replace \ **type**\  \ **name**\  \ **new_value**\

The \ **replace**\  味着它将为 \ **type**\ 类型的 \ **name**\ 符号生成交叉引
用，但是它将使用 \ **new_value**\ 来取代默认的替换规则。


``namespace``\ 语句的语法为::

    namespace <namespace>

它设置生成交叉引用时使用的C命名空间，例如\ ``namespace MC``。
``replace``\ 规则可以覆盖这个命名空间。

``ignore``\ 和\ ``replace``\ 语句中的\ ``type``\ 可以是以下任一项：


\ **ioctl**\

 ignore 或 replace 语句应用于ioctl定义，如：

 #define	VIDIOC_DBG_S_REGISTER 	 _IOW('V', 79, struct v4l2_dbg_register)



\ **define**\

 ignore 或 replace 语句应用于在<C文件>中找到的任何其他 ``#define`` 。



\ **typedef**\

 ignore 和 replace 语句应用于<C文件>中的typedef语句。



\ **struct**\

 ignore 和 replace 语句应用于<C文件>中的结构体名称语句。



\ **enum**\

 ignore 和 replace 语句应用于<C文件>中的枚举名称语句。



\ **symbol**\

 ignore 和 replace 语句应用于<C文件>中的枚举值名称语句。

 replace语句中， \ **new_value**\  会自动使用 \ **typedef**\ , \ **enum**\
 和 \ **struct**\ 类型的 :c:type: 引用；以及 \ **ioctl**\ , \ **define**\  和
 \ **symbol**\ 类型的  :ref: 。引用的类型也可以在replace语句中显式定义。


示例
~~~~


ignore define _VIDEODEV2_H


忽略<C文件>中的 #define _VIDEODEV2_H 。

ignore symbol PRIVATE


如下结构体：

enum foo { BAR1, BAR2, PRIVATE };

不会为 \ **PRIVATE**\ 生成交叉引用。

replace symbol BAR1 :c:type:\`foo\`
replace symbol BAR2 :c:type:\`foo\`


如下结构体：

enum foo { BAR1, BAR2, PRIVATE };

它会让BAR1和BAR2枚举符号交叉引用C域中的foo符号。



缺陷
~~~~


请向Mauro Carvalho Chehab <mchehab@kernel.org>报告有关缺陷。

中文翻译问题请找中文翻译维护者。


版权
~~~~


版权所有 (c) 2016 Mauro Carvalho Chehab <mchehab+samsung@kernel.org>

许可证 GPLv2：GNU GPL version 2 <https://gnu.org/licenses/gpl.html>

这是自由软件：你可以自由地修改和重新发布它。
在法律允许的范围内，**不提供任何保证**。
