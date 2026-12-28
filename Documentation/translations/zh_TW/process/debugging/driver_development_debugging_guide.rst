.. SPDX-License-Identifier: GPL-2.0

.. include:: ../../disclaimer-zh_TW.rst

:Original: Documentation/process/debugging/driver_development_debugging_guide.rst

======================
驅動程式開發的除錯建議
======================

本文件是對裝置驅動程式除錯的一般起點和查閱資料。
本指南著重於需要重新編譯模組或核心的除錯方式，而
Documentation/translations/zh_TW/process/debugging/userspace_debugging_guide.rst
則會帶你了解動態除錯、ftrace 等工具，以及其他有助於對問題和行為除錯的工具。
一般除錯建議請見 Documentation/translations/zh_TW/process/debugging/index.rst 。

.. contents::
    :depth: 3

以下各節介紹你可以使用的工具。

printk() 及其相關函式
---------------------

這些是 printf() 的衍生函式，它們的輸出目的地各不相同，有些支援動態開啟或關閉，
有些則不支援。

簡單的 printk()
~~~~~~~~~~~~~~~

經典的方法，對於快速而粗略地開發新模組，或是擷取疑難排解所需的任意資料，都非常
有效。

先決條件：``CONFIG_PRINTK`` （通常預設啟用）

**優點**：

- 不需要學習任何東西，使用簡單
- 容易依你的需求精確修改（例如資料的格式化，請見
  :doc:`/core-api/printk-formats`，以及在日誌中的可見度）
- 可能造成程式碼執行延遲（有助於確認時序是否是影響因素）

**缺點**：

- 需要重新建置核心或模組
- 可能造成程式碼執行延遲（這可能導致問題無法重現）

完整文件請見 :doc:`/core-api/printk-basics`

Trace_printk
~~~~~~~~~~~~

先決條件：``CONFIG_DYNAMIC_FTRACE`` 和 ``#include <linux/ftrace.h>``

它使用起來比 printk() 稍微不方便一點，因為你必須從追蹤檔案而不是核心日誌中讀取
訊息（請見 :ref:`tw_read_ftrace_log`），但當 printk() 為程式碼執行增加了不想
要的延遲，導致問題時有時無或被隱藏時，它就非常有用。

如果這樣的處理仍然造成時序問題，你可以試試 trace_puts()。

完整文件請見 trace_printk()

dev_dbg
~~~~~~~

列印敘述，可以用動態除錯（請見
Documentation/translations/zh_TW/process/debugging/userspace_debugging_guide.rst
的「動態除錯」一節）來控制，並包含在該情境中所使用的裝置的額外資訊。

**什麼時候適合把除錯列印留在程式碼中？**

永久保留的除錯敘述，必須對開發者排解驅動程式的異常行為有所幫助。判斷這一點與其
說是科學，不如說是一門藝術，不過
Documentation/translations/zh_TW/process/coding-style.rst 的「13) 列印核心訊
息」一節提供了一些準則。幾乎在所有情況下，除錯敘述都不應送進上游，因為正常運作
的驅動程式應該是安靜的。

自訂 printk
~~~~~~~~~~~

範例::

  #define core_dbg(fmt, arg...) do { \
	  if (core_debug) \
		  printk(KERN_DEBUG pr_fmt("core: " fmt), ## arg); \
	  } while (0)

**什麼時候應該這麼做？**

最好直接使用 pr_debug()，之後可以用動態除錯來開啟或關閉。此外，許多驅動程式會
透過由模組參數設定的變數（例如 ``core_debug``）來啟用這些列印。不過，模組參數
`已經不再建議使用 <https://lore.kernel.org/all/2024032757-surcharge-grime-d3dd@gregkh>`_。

Ftrace
------

建立自訂的 Ftrace 追蹤點
~~~~~~~~~~~~~~~~~~~~~~~~

追蹤點會在你的程式碼中加入一個掛鉤（hook），當該追蹤點啟用時，這個掛鉤就會被呼
叫並記錄下來。例如，在除錯過程中，它可以用來追蹤是否執行到某個條件分支，或是在
程式碼流程的特定位置傾印內部狀態。

這裡有一份關於 :ref:`如何實作新的追蹤點 <trace/tracepoints:usage>` 的基本說明。

完整的事件追蹤文件請見 :doc:`/trace/events`

完整的 Ftrace 文件請見 :doc:`/trace/ftrace`

DebugFS
-------

先決條件：``CONFIG_DEBUG_FS`` 和 ``#include <linux/debugfs.h>``

DebugFS 與其他除錯方法不同，它不會把訊息寫入核心日誌，也不會在程式碼中加入追
蹤。相反地，它讓開發者可以操作一組檔案。你可以用這些檔案儲存變數的值，或產生暫
存器或記憶體的傾印；你也可以讓這些檔案可寫入，用來修改驅動程式中的值或設定。

可能的使用情境包括：

- 儲存暫存器的值
- 追蹤變數
- 儲存錯誤
- 儲存設定
- 切換某項設定，例如開啟或關閉除錯
- 錯誤注入

當資料傾印的大小難以在一般核心日誌中消化時（例如傾印原始位元流資料時），或者當
你不需要隨時關注所有的值、但希望能夠檢視它們時，這特別有用。

一般的做法是：

- 在 probe 期間建立目錄（``struct dentry *parent =
  debugfs_create_dir("my_driver", NULL);``）
- 建立檔案（``debugfs_create_u32("my_value", 444, parent, &my_variable);``）

  - 在這個範例中，該檔案位於 ``/sys/kernel/debug/my_driver/my_value`` （使用
    者、群組和所有人都具有讀取權限）
  - 對該檔案的任何讀取，都會回傳變數 ``my_variable`` 目前的內容

- 移除裝置時清理目錄（``debugfs_remove(parent);``）

完整文件請見 :doc:`/filesystems/debugfs`。

KASAN、UBSAN、lockdep 與其他錯誤檢查工具
----------------------------------------

KASAN（Kernel Address Sanitizer）
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

先決條件：``CONFIG_KASAN``

KASAN 是一個動態記憶體錯誤偵測工具，有助於找出釋放後使用（use-after-free）和越
界（out-of-bounds）的缺陷。它使用編譯期插樁（instrumentation）來檢查每一次記憶
體存取。

完整文件請見 :doc:`/dev-tools/kasan`。

UBSAN（Undefined Behavior Sanitizer）
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

先決條件：``CONFIG_UBSAN``

UBSAN 依靠編譯器插樁和執行期檢查來偵測未定義行為。它的設計目標是找出各式各樣的
問題，包括有號整數溢位、陣列索引越界等。

完整文件請見 :doc:`/dev-tools/ubsan`

lockdep（Lock Dependency Validator）
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

先決條件：``CONFIG_DEBUG_LOCKDEP``

lockdep 是一個執行期的鎖相依性驗證工具，可以偵測核心中潛在的死結，以及其他與上
鎖相關的問題。它會追蹤鎖的取得與釋放，建立相依關係圖，並分析其中是否有潛在的死
結。lockdep 對於驗證核心中取鎖順序的正確性特別有用。

PSI（Pressure stall information tracking）
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

先決條件：``CONFIG_PSI``

PSI 是一種測量工具，用來找出硬體資源過度超額使用（overcommit）的情況；這種情況
可能造成效能中斷，甚至導致 OOM 終止行程。

裝置 coredump
-------------

先決條件：``CONFIG_DEV_COREDUMP`` 和 ``#include <linux/devcoredump.h>``

提供基礎設施，讓驅動程式能把任意資料提供給使用者空間。它最常與 udev 或類似的使
用者空間應用程式搭配使用，由這些程式監聽表示傾印已就緒的核心 uevent。Udev 有規
則可以把該檔案複製到某處，以供長期儲存和分析，因為在預設情況下，傾印的資料會在
預設的 5 分鐘後自動清理。這些資料可以用驅動程式專屬的工具或 GDB 來分析。

裝置 coredump 可以用 vmalloc 區域、讀取與釋放方法，或是 scatter/gather 清單來
建立。

你可以在下列位置找到實作範例：
`drivers/media/platform/qcom/venus/core.c
<https://elixir.bootlin.com/linux/v6.11.6/source/drivers/media/platform/qcom/venus/core.c#L30>`__、
藍牙 HCI 層、幾個無線驅動程式，以及幾個 DRM 驅動程式。

devcoredump 介面
~~~~~~~~~~~~~~~~

該 API 在以下核心程式碼中：

include/linux/devcoredump.h

drivers/base/devcoredump.c

**Copyright** ©2024 : Collabora
