.. SPDX-License-Identifier: GPL-2.0

.. include:: ../../disclaimer-zh_TW.rst

:Original: Documentation/process/debugging/kgdb.rst

===================================
使用 kgdb、kdb 與核心除錯器內部機制
===================================

:作者: Jason Wessel

簡介
====

核心有兩個不同的除錯器前端（kdb 和 kgdb），它們都與 debug core 介接。如果你在
編譯期和執行期正確地設定核心，就可以使用其中任一個除錯器前端，並在兩者之間動態
切換。

Kdb 是一個簡易的 shell 風格介面，你可以在系統主控台上透過鍵盤或序列主控台使用
它。你可以用它來檢查記憶體、暫存器、行程清單、dmesg，甚至設定中斷點，讓程式在
某個位置停下來。Kdb 不是原始碼層級的除錯器，不過你可以設定中斷點，並進行一些基
本的核心執行控制。Kdb 的主要目的是進行一些分析，以協助開發或診斷核心問題。如果
程式碼是以 ``CONFIG_KALLSYMS`` 建置的，你就可以用名稱存取核心內建部分或核心模
組中的某些符號。

Kgdb 的目的是作為 Linux 核心的原始碼層級除錯器。它與 gdb 搭配使用，對 Linux 核
心除錯。其設想是，gdb 可以用來「中斷進入」核心，以檢查記憶體和變數，並查看呼叫
堆疊的資訊，就像應用程式開發者用 gdb 對應用程式除錯一樣。你可以在核心程式碼中
放置中斷點，並進行一些有限的單步執行。

使用 kgdb 需要兩台機器。其中一台是開發機，另一台是目標機。要除錯的核心在目標機
上執行。開發機則針對包含符號的 vmlinux 檔案（而不是 bzImage、zImage、uImage 等
開機映像檔）執行一個 gdb 實例。開發者在 gdb 中指定連線參數，並連接到 kgdb。開
發者以哪一種方式用 gdb 連線，取決於測試機的核心中有哪些可用的 kgdb I/O 模組，
這些模組可以編譯為內建，也可以編譯為可載入的核心模組。

編譯核心
========

-  為了能夠編譯 kdb，你必須先啟用 kgdb。

-  kgdb 測試的編譯選項在 kgdb 測試套件一章中說明。

kgdb 的核心設定選項
-------------------

要啟用 ``CONFIG_KGDB``，請在
:menuselection:`Kernel hacking --> Kernel debugging` 下尋找，並選擇
:menuselection:`KGDB: kernel debugger`。

雖然 vmlinux 檔案中有符號並不是硬性要求，但沒有符號資料的 gdb 往往不太有用，所
以你會想要開啟 ``CONFIG_DEBUG_INFO``，它在設定選單中稱為
:menuselection:`Compile the kernel with debug info`。

建議（但不強制）你開啟 ``CONFIG_FRAME_POINTER`` 核心選項，它在設定選單中稱為
:menuselection:`Compile the kernel with frame pointers`。這個選項會在編譯出的
可執行檔中插入程式碼，在不同的位置把框架資訊儲存到暫存器或堆疊中，讓 gdb 這類
除錯器在對核心除錯時，能更準確地建構堆疊回溯。

如果你使用的架構支援核心選項 ``CONFIG_STRICT_KERNEL_RWX``，你應該考慮把它關
閉。這個選項會使軟體中斷點無法使用，因為它會把核心記憶體空間的某些區域標記為唯
讀。如果 kgdb 支援你所使用架構的硬體中斷點，而你希望在開啟
``CONFIG_STRICT_KERNEL_RWX`` 選項的情況下執行，就可以使用硬體中斷點，否則你就
需要關閉這個選項。

接下來，你應該選擇一個或多個 I/O 驅動程式，把除錯主機與被除錯的目標連接起來。
早期開機除錯需要支援早期除錯的 KGDB I/O 驅動程式，而且該驅動程式必須直接內建到
核心中。Kgdb I/O 驅動程式是透過核心參數或模組參數來設定的，你可以在說明參數
kgdboc 的章節中了解更多。

以下是一組範例 ``.config`` 符號，用來為 kgdb 啟用或停用相關選項::

  # CONFIG_STRICT_KERNEL_RWX is not set
  CONFIG_FRAME_POINTER=y
  CONFIG_KGDB=y
  CONFIG_KGDB_SERIAL_CONSOLE=y

kdb 的核心設定選項
------------------

Kdb 比建構在核心的 debug core 之上的簡單 gdbstub 要複雜得多。Kdb 必須實作一個
shell，還在核心的其他部分加入了一些輔助函式，負責印出有趣的資料，例如你執行
``lsmod`` 或 ``ps`` 時會看到的內容。要把 kdb 建置到核心中，請依照與 kgdb 相同
的步驟進行。

kdb 的主要設定選項是 ``CONFIG_KGDB_KDB``，它在設定選單中稱為
:menuselection:`KGDB_KDB: include kdb frontend for kgdb`。理論上，如果你打算在
序列埠上使用 kdb，在設定 kgdb 時應該就已經選擇了 I/O 驅動程式，例如
``CONFIG_KGDB_SERIAL_CONSOLE`` 介面。

如果你想搭配 kdb 使用 PS/2 樣式的鍵盤，就要選擇 ``CONFIG_KDB_KEYBOARD``，它在
設定選單中稱為 :menuselection:`KGDB_KDB: keyboard as input device`。
``CONFIG_KDB_KEYBOARD`` 選項在 kgdb 的 gdb 介面中沒有任何用途。
``CONFIG_KDB_KEYBOARD`` 選項只適用於 kdb。

以下是一組範例 ``.config`` 符號，用來啟用或停用 kdb::

  # CONFIG_STRICT_KERNEL_RWX is not set
  CONFIG_FRAME_POINTER=y
  CONFIG_KGDB=y
  CONFIG_KGDB_SERIAL_CONSOLE=y
  CONFIG_KGDB_KDB=y
  CONFIG_KDB_KEYBOARD=y

核心除錯器開機參數
==================

本節說明影響核心除錯器設定的各種執行期核心參數。下一章會介紹 kdb 和 kgdb 的使
用方式，並提供一些設定參數的範例。

核心參數：kgdboc
----------------

kgdboc 驅動程式的名稱原本是「kgdb over console」的縮寫。如今，它是設定 gdb 如
何與 kgdb 通訊，以及設定你想用哪些裝置與 kdb shell 互動的主要機制。

對於 kgdb/gdb，kgdboc 的設計是使用單一序列埠。它的目的是涵蓋這樣的情況：你想把
序列主控台作為主要主控台使用，同時也用它進行核心除錯。你也可以在未指定為系統主
控台的序列埠上使用 kgdb。Kgdboc 可以設定為核心內建，也可以設定為可載入的核心模
組。只有把 kgdboc 建置為核心內建時，才能使用 ``kgdbwait`` 和早期除錯。

你也可以選擇啟用 kms（Kernel Mode Setting）整合。當你搭配 kgdboc 使用 kms，而
且你的視訊驅動程式具有原子模式設定（atomic mode setting）掛鉤時，就可以在圖形
主控台上進入除錯器。當核心恢復執行時，會還原先前的圖形模式。這項整合可以作為有
用的工具，協助診斷當機，或用 kdb 分析記憶體，同時仍允許執行完整的圖形主控台應
用程式。

kgdboc 參數
~~~~~~~~~~~

用法::

	kgdboc=[kms][[,]kbd][[,]serial_device][,baud]

如果你同時使用任何可選設定，就必須遵守上面列出的順序。

縮寫：

-  kms = Kernel Mode Setting（核心模式設定）

-  kbd = Keyboard（鍵盤）

視你使用的是 kdb 和／或 kgdb 而定，你可以在下列其中一種情境中，設定 kgdboc 使
用鍵盤和／或序列裝置。如果你同時使用任何可選設定，就必須遵守上面列出的順序。使
用 kms + 僅 gdb 通常不是有用的組合。

使用可載入模組或內建
^^^^^^^^^^^^^^^^^^^^

1. 作為核心內建：

   使用核心開機參數::

	kgdboc=<tty-device>,[baud]

2. 作為可載入的核心模組：

   使用命令::

	modprobe kgdboc kgdboc=<tty-device>,[baud]

   以下是兩個範例，說明 kgdboc 字串可能的格式。第一個適用於使用第一個序列埠的
   x86 目標。第二個範例適用於使用第二個序列埠的 ARM Versatile AB。

   1. ``kgdboc=ttyS0,115200``

   2. ``kgdboc=ttyAMA1,115200``

在執行期用 sysfs 設定 kgdboc
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

在執行期，你可以把參數寫入 sysfs 來啟用或停用 kgdboc。以下是兩個範例：

1. 在 ttyS0 上啟用 kgdboc::

	echo ttyS0 > /sys/module/kgdboc/parameters/kgdboc

2. 停用 kgdboc::

	echo "" > /sys/module/kgdboc/parameters/kgdboc

.. note::

   如果你是在已經設定好或已經開啟的 tty 上設定主控台，就不需要指定鮑率（baud）。

更多範例
^^^^^^^^

視你使用的是 kdb 和／或 kgdb 而定，你可以在下列其中一種情境中，設定 kgdboc 使
用鍵盤和／或序列裝置。

1. 只透過序列埠使用 kdb 和 kgdb::

	kgdboc=<serial_device>[,baud]

   範例::

	kgdboc=ttyS0,115200

2. 透過鍵盤和序列埠使用 kdb 和 kgdb::

	kgdboc=kbd,<serial_device>[,baud]

   範例::

	kgdboc=kbd,ttyS0,115200

3. 透過鍵盤使用 kdb::

	kgdboc=kbd

4. 搭配核心模式設定使用 kdb::

	kgdboc=kms,kbd

5. 搭配核心模式設定使用 kdb，並透過序列埠使用 kgdb::

	kgdboc=kms,kbd,ttyS0,115200

.. note::

   Kgdboc 不支援透過 gdb 遠端協定中斷目標。你必須手動發送 `SysRq-G`，除非你有
   一個代理程式，能把主控台輸出分流到終端機程式。主控台代理程式有一個供除錯器
   使用的獨立 TCP 連接埠，以及一個供「人類」主控台使用的獨立 TCP 連接埠。代理
   程式可以替你處理 `SysRq-G` 的發送。

在沒有除錯器代理程式的情況下使用 kgdboc 時，你可能會在兩個進入點之一連接除錯
器。如果在你載入 kgdboc 之後發生例外，主控台上應該會印出一則訊息，說明它正在等
待除錯器。這種情況下，你要中斷終端機程式的連線，然後改為連接除錯器。如果你想中
斷目標系統並強制進入除錯工作階段，就必須發出 `Sysrq` 序列，然後輸入字母 `g`。
接著中斷終端機工作階段的連線，並連接 gdb。如果你不喜歡這樣，可以選擇修改 gdb，
讓它也在初次連線時替你發送 `SysRq-G`，或者使用除錯器代理程式，這樣未經修改的
gdb 也能進行除錯。

核心參數：``kgdboc_earlycon``
-----------------------------

如果你指定了核心參數 ``kgdboc_earlycon``，而且你的序列驅動程式註冊了支援輪詢的
開機主控台（不需要中斷，並實作了非阻塞的 read() 函式），kgdb 就會嘗試使用開機
主控台運作，直到它能切換到由 ``kgdboc`` 參數指定的一般 tty 驅動程式為止。

通常只有一個開機主控台（特別是有實作 read() 函式的），所以只要單獨加上
``kgdboc_earlycon`` 就足以讓它運作。如果你有多個開機主控台，可以加上開機主控台
的名稱來區分。請注意，對於同一個連接埠，透過開機主控台層註冊的名稱與透過 tty
層註冊的名稱並不相同。

例如，在某塊開發板上，若要明確指定，你可以這樣做::

   kgdboc_earlycon=qcom_geni kgdboc=ttyMSM0

如果裝置上唯一的開機主控台是「qcom_geni」，就可以簡化為::

   kgdboc_earlycon kgdboc=ttyMSM0

核心參數：``kgdbwait``
----------------------

核心命令列選項 ``kgdbwait`` 會讓 kgdb 在核心開機期間等待除錯器連線。只有當你把
kgdb I/O 驅動程式編譯到核心中，並以核心命令列選項指定了 I/O 驅動程式的設定時，
才能使用這個選項。在核心命令列中，kgdbwait 參數一定要放在 kgdb I/O 驅動程式的
設定參數之後，否則在要求核心使用 I/O 驅動程式來等待之前，該驅動程式還沒有設定
好。

使用這個選項時，核心會在 I/O 驅動程式和架構所允許的最早時間點停下來等待。如果
你把 kgdb I/O 驅動程式建置為可載入的核心模組，kgdbwait 就不會有任何作用。

核心參數：``kgdbcon``
---------------------

``kgdbcon`` 功能讓你在 gdb 連接到核心時，可以在 gdb 中看到 printk() 訊息。Kdb
不使用 kgdbcon 功能。

當除錯器已連接並在執行時，kgdb 支援使用 gdb 序列協定把主控台訊息發送給除錯器。
有兩種方法可以啟用這項功能。

1. 用核心命令列選項啟用::

	kgdbcon

2. 在設定 I/O 驅動程式之前使用 sysfs::

	echo 1 > /sys/module/debug_core/parameters/kgdb_use_con

.. note::

   如果你在設定 kgdb I/O 驅動程式之後才這麼做，該設定要到下一次重新設定 I/O 時
   才會生效。

.. important::

   你不能在作為使用中系統主控台的 tty 上使用 kgdboc + kgdbcon。錯誤用法的一個
   例子是::

	console=ttyS0,115200 kgdboc=ttyS0 kgdbcon

你可以在不是系統主控台的 tty 上，搭配 kgdboc 使用這個選項。

執行期參數：``kgdbreboot``
--------------------------

kgdbreboot 功能讓你可以更改除錯器處理重新開機通知的方式。行為有 3 種選擇。預設
行為一律設為 0。

.. tabularcolumns:: |p{0.4cm}|p{11.5cm}|p{5.6cm}|

.. flat-table::
  :widths: 1 10 8

  * - 1
    - ``echo -1 > /sys/module/debug_core/parameters/kgdbreboot``
    - 完全忽略重新開機通知。

  * - 2
    - ``echo 0 > /sys/module/debug_core/parameters/kgdbreboot``
    - 向任何已附加的除錯器用戶端發送分離（detach）訊息。

  * - 3
    - ``echo 1 > /sys/module/debug_core/parameters/kgdbreboot``
    - 收到重新開機通知時進入除錯器。

核心參數：``nokaslr``
---------------------

如果你使用的架構預設啟用 KASLR，你應該考慮把它關閉。KASLR 會隨機化核心映像檔所
對應到的虛擬位址，這會讓 gdb 感到混亂，因為 gdb 是從 vmlinux 的符號表解析核心
符號的位址。

核心參數：``rodata``
--------------------

在某些架構（例如 arm64）上，``CONFIG_STRICT_KERNEL_RWX`` 預設開啟，而且在
menuconfig 中看不到；在這種情況下，你可以把 ``rodata=off`` 傳給核心。

使用 kdb
========

在序列埠上使用 kdb 的快速入門
-----------------------------

這是如何使用 kdb 的快速範例。

1. 在開機時用核心參數設定 kgdboc::

	console=ttyS0,115200 kgdboc=ttyS0,115200 nokaslr

   或者

   在核心開機之後設定 kgdboc；假設你使用的是序列埠主控台::

	echo ttyS0 > /sys/module/kgdboc/parameters/kgdboc

2. 手動進入核心除錯器，或等待 oops 或錯誤（fault）發生。手動進入核心除錯器有幾
   種方法；所有方法都要用到 `SysRq-G`，這表示你必須在核心設定中啟用了
   ``CONFIG_MAGIC_SYSRQ=y``。

   -  以 root 身分登入或具有超級使用者工作階段時，可以執行::

	echo g > /proc/sysrq-trigger

   -  使用 minicom 2.2 的範例

      按下：`CTRL-A` `f` `g`

   -  當你已經 telnet 到支援發送遠端 break 的終端伺服器時

      按下：`CTRL-]`

      輸入：``send break``

      按下：`Enter` `g`

3. 在 kdb 提示字元下，你可以執行 ``help`` 命令，查看可用命令的完整清單。

   kdb 中一些有用的命令包括：

   =========== =================================================================
   ``lsmod``   顯示核心模組載入的位置
   ``ps``      只顯示活躍的行程
   ``ps A``    顯示所有行程
   ``summary`` 顯示核心版本資訊和記憶體使用情況
   ``bt``      使用 dump_stack() 取得目前行程的回溯
   ``dmesg``   查看核心 syslog 緩衝區
   ``go``      讓系統繼續執行
   =========== =================================================================

4. 使用完 kdb 之後，你需要考慮重新啟動系統，或使用 ``go`` 命令恢復正常的核心執
   行。如果你已經讓核心暫停了很長一段時間，那些依賴即時網路連線或任何與實際時
   鐘時間有關的應用程式可能會受到不利影響，所以在使用核心除錯器時，你應該把這
   一點納入考量。

使用鍵盤連接主控台的 kdb 快速入門
---------------------------------

這是如何搭配鍵盤使用 kdb 的快速範例。

1. 在開機時用核心參數設定 kgdboc::

	kgdboc=kbd

   或者

   在核心開機之後設定 kgdboc::

	echo kbd > /sys/module/kgdboc/parameters/kgdboc

2. 手動進入核心除錯器，或等待 oops 或錯誤（fault）發生。手動進入核心除錯器有幾
   種方法；所有方法都要用到 `SysRq-G`，這表示你必須在核心設定中啟用了
   ``CONFIG_MAGIC_SYSRQ=y``。

   -  以 root 身分登入或具有超級使用者工作階段時，可以執行::

	echo g > /proc/sysrq-trigger

   -  使用筆記型電腦鍵盤的範例：

      按住：`Alt`

      按住：`Fn`

      按下並放開標示為此名稱的按鍵：`SysRq`

      放開：`Fn`

      按下並放開：`g`

      放開：`Alt`

   -  使用 PS/2 101 鍵鍵盤的範例

      按住：`Alt`

      按下並放開標示為此名稱的按鍵：`SysRq`

      按下並放開：`g`

      放開：`Alt`

3. 現在輸入 kdb 命令，例如 ``help``、``dmesg``、``bt``，或輸入 ``go`` 繼續核心
   的執行。

使用 kgdb / gdb
===============

為了使用 kgdb，你必須把設定資訊傳給其中一個 kgdb I/O 驅動程式來啟用它。如果你
沒有傳入任何設定資訊，kgdb 就不會做任何事。只有在載入並設定了 kgdb I/O 驅動程
式時，kgdb 才會主動掛接到核心的陷阱（trap）掛鉤。如果你取消設定 kgdb I/O 驅動
程式，kgdb 就會取消註冊所有的核心掛鉤點。

如果啟用了 ``CONFIG_SYSFS`` 和 ``CONFIG_MODULES``，所有 kgdb I/O 驅動程式都可
以在執行期重新設定，方法是把新的設定字串 echo 到
``/sys/module/<driver>/parameters/<option>``。傳入空字串就可以取消該驅動程式的
設定。在除錯器已附加的期間，你無法更改設定。在嘗試取消設定 kgdb I/O 驅動程式之
前，請務必先用 ``detach`` 命令分離除錯器。

用 gdb 連接序列埠
-----------------

1. 設定 kgdboc

   在開機時用核心參數設定 kgdboc::

	kgdboc=ttyS0,115200

   或者

   在核心開機之後設定 kgdboc::

	echo ttyS0 > /sys/module/kgdboc/parameters/kgdboc

2. 停止核心執行（中斷進入除錯器）

   為了透過 kgdboc 連接到 gdb，必須先停止核心。停止核心有幾種方法，包括使用
   kgdbwait 作為開機參數、透過 `SysRq-G`，或讓核心執行到發生例外，並在那裡等待
   除錯器附加。

   -  以 root 身分登入或具有超級使用者工作階段時，可以執行::

	echo g > /proc/sysrq-trigger

   -  使用 minicom 2.2 的範例

      按下：`CTRL-A` `f` `g`

   -  當你已經 telnet 到支援發送遠端 break 的終端伺服器時

      按下：`CTRL-]`

      輸入：``send break``

      按下：`Enter` `g`

3. 從 gdb 連接

   範例（使用直接連接的連接埠）::

           % gdb ./vmlinux
           (gdb) set serial baud 115200
           (gdb) target remote /dev/ttyS0


   範例（kgdb 連接到 TCP 連接埠 2012 上的終端伺服器）::

           % gdb ./vmlinux
           (gdb) target remote 192.168.2.2:2012


   連接之後，你就可以像對應用程式除錯那樣對核心除錯。

   如果你在連接時遇到問題，或者在除錯時發生了嚴重的錯誤，最常見的做法是讓 gdb
   詳細輸出它與目標的通訊內容。你可以在發出 ``target remote`` 命令之前，輸入下
   列命令來做到這一點::

	set debug remote 1

請記住，如果你在 gdb 中選擇繼續執行，而需要再次「中斷進入」，就需要再發出一次
`SysRq-G`。你可以在 ``sys_sync`` 設定中斷點，輕鬆地建立一個簡單的進入點，然後
就可以從 shell 或腳本執行 ``sync`` 來中斷進入除錯器。

kgdb 與 kdb 的互通性
====================

你可以在 kdb 和 kgdb 之間動態切換。debug core 會記住你上次使用的是哪一個，並自動
以相同的模式啟動。

在 kdb 和 kgdb 之間切換
-----------------------

從 kgdb 切換到 kdb
~~~~~~~~~~~~~~~~~~

從 kgdb 切換到 kdb 有兩種方法：你可以用 gdb 發出 maintenance packet，或者可以
盲打命令 ``$3#33``。每當核心除錯器在 kgdb 模式下停止時，它會印出訊息
``KGDB or $3#33 for KDB``。請務必注意，你必須一次就正確地輸入這個序列。你不能
輸入退格鍵或刪除鍵，因為 kgdb 會把它們解讀為除錯串流的一部分。

1. 盲打下列內容，從 kgdb 切換到 kdb::

	$3#33

2. 用 gdb 從 kgdb 切換到 kdb::

	maintenance packet 3

   .. note::

     現在你必須終止 gdb。通常你會按下 `CTRL-Z`，然後發出命令::

	kill -9 %

從 kdb 切換到 kgdb
~~~~~~~~~~~~~~~~~~

從 kdb 切換到 kgdb 有兩種方法。你可以在 kdb shell 提示字元下發出 kgdb 命令，手
動進入 kgdb 模式；也可以在 kdb shell 提示字元處於作用中時連接 gdb。kdb shell
會尋找 gdb 透過 gdb 遠端協定通常會最先發出的命令，如果它看到其中一個命令，就會
自動切換到 kgdb 模式。

1. 在 kdb 中發出命令::

	kgdb

2. 在 kdb 提示字元下，中斷終端機程式的連線，並改為連接 gdb。

從 gdb 執行 kdb 命令
--------------------

你可以使用 gdb monitor 命令，從 gdb 執行有限的一組 kdb 命令。你不會想執行任何
執行控制或中斷點操作，因為這可能會擾亂核心除錯器的狀態。如果已經連接 gdb，就應
該用 gdb 進行中斷點和執行控制操作。比較有用的命令是 lsmod、dmesg、ps，或者也許
還有一些記憶體資訊命令。要查看所有 kdb 命令，可以執行 ``monitor help``。

範例::

    (gdb) monitor ps
    1 idle process (state I) and
    27 sleeping system daemon (state M) processes suppressed,
    use 'ps A' to see all.
    Task Addr       Pid   Parent [*] cpu State Thread     Command

    0xc78291d0        1        0  0    0   S  0xc7829404  init
    0xc7954150      942        1  0    0   S  0xc7954384  dropbear
    0xc78789c0      944        1  0    0   S  0xc7878bf4  sh
    (gdb)

kgdb 測試套件
=============

在核心設定中啟用 kgdb 時，你也可以選擇啟用設定參數 ``KGDB_TESTS``。開啟這個選
項會啟用一個特殊的 kgdb I/O 模組，它是為了測試 kgdb 內部函式而設計的。

kgdb 測試主要是供開發者測試 kgdb 的內部機制，也是開發新的 kgdb 架構專屬實作時
的工具。這些測試其實不是給 Linux 核心的終端使用者使用的。主要的文件來源是查看
``drivers/misc/kgdbts.c`` 檔案。

也可以在編譯期設定核心設定參數 ``KGDB_TESTS_ON_BOOT``，讓 kgdb 測試套件執行主
要的一組測試。這個特定選項的目標是自動化迴歸測試，不需要修改核心開機設定參數。
如果開啟了這個選項，可以指定 ``kgdbts=`` 作為核心開機參數來停用 kgdb 測試套
件。

核心除錯器內部機制
==================

架構細節
--------

核心除錯器由數個元件組成：

1. debug core

   debug core 位於 ``kernel/debug/debug_core.c``。它包含：

   -  通用的作業系統例外處理常式，其中包括在多 CPU 系統上把各處理器同步到停止
      狀態。

   -  與 kgdb I/O 驅動程式溝通的 API

   -  呼叫架構專屬 kgdb 實作的 API

   -  在使用除錯器時，安全地讀寫記憶體的邏輯

   -  軟體中斷點的完整實作，除非被架構覆寫

   -  叫用 debug core 的 kdb 或 kgdb 前端的 API。

   -  用於原子核心模式設定的結構和回呼 API。

      .. note:: kms 回呼函式是在 kgdboc 中被叫用的。

2. kgdb 架構專屬實作

   這個實作通常位於 ``arch/*/kernel/kgdb.c``。舉例來說，
   ``arch/x86/kernel/kgdb.c`` 包含了實作硬體中斷點的細節，以及為這個架構上的陷
   阱處理常式動態註冊和取消註冊的初始化工作。架構專屬的部分實作了：

   -  包含一個架構專屬的陷阱捕捉器，它會叫用 kgdb_handle_exception()，讓 kgdb
      開始工作

   -  gdb 專屬封包格式與 struct pt_regs 之間的雙向轉換

   -  架構專屬陷阱掛鉤的註冊和取消註冊

   -  任何特殊的例外處理和清理

   -  NMI 例外處理和清理

   -  （可選）硬體中斷點

3. gdbstub 前端（又稱 kgdb）

   gdbstub 位於 ``kernel/debug/gdbstub.c``。它包含：

   -  實作 gdb 序列協定的所有邏輯

4. kdb 前端

   kdb 除錯器 shell 分為數個元件。kdb 的主體位於 kernel/debug/kdb。在其他一些
   核心元件中有許多輔助函式，讓 kdb 可以在不取得可能導致核心死結的鎖的情況下，
   檢查和回報核心的相關資訊。kdb 的主體實作了下列功能。

   -  一個簡單的 shell

   -  kdb 的主要命令集

   -  用來註冊額外 kdb shell 命令的註冊 API。

      -  ``ftdump`` 命令是獨立 kdb 模組的一個好例子，它用來傾印 ftrace 緩衝
         區。請見：``kernel/trace/trace_kdb.c``

      -  關於如何動態註冊新的 kdb 命令，你可以從 ``samples/kdb/kdb_hello.c``
         建置 kdb_hello.ko 核心模組作為範例。要建置這個範例，可以在核心設定中
         設定 ``CONFIG_SAMPLES=y`` 和 ``CONFIG_SAMPLE_KDB=m``。之後執行
         ``modprobe kdb_hello``，下次進入 kdb shell 時，就可以執行 ``hello``
         命令。

   -  kdb_printf() 的實作，它會繞過核心日誌，直接向 I/O 驅動程式發出訊息。

   -  kdb shell 的軟體／硬體中斷點管理

5. kgdb I/O 驅動程式

   每個 kgdb I/O 驅動程式都必須提供下列項目的實作：

   -  透過內建或模組進行設定

   -  動態設定和 kgdb 掛鉤註冊呼叫

   -  讀取和寫入字元的介面

   -  從 kgdb 主體取消設定時的清理處理常式

   -  （可選）早期除錯方法

   任何 kgdb I/O 驅動程式都必須與硬體非常緊密地配合運作，而且其運作方式不得啟
   用中斷，也不得在沒有完全還原的情況下更改系統上下文的其他部分。當 kgdb 主體
   需要輸入時，會反覆「輪詢」kgdb I/O 驅動程式以取得字元。如果沒有可用的資料，
   I/O 驅動程式應該立即返回。這麼做可以為未來保留觸碰看門狗硬體的可能性，讓目
   標系統在啟用看門狗時不會重置。

如果你打算為新的架構加入 kgdb 架構專屬支援，該架構應該在其架構專屬的 Kconfig
檔案中定義 ``HAVE_ARCH_KGDB``。這會為該架構啟用 kgdb，此時你就必須建立架構專屬
的 kgdb 實作。

每個架構都必須在其 ``asm/kgdb.h`` 檔案中設定幾個旗標。它們是：

-  ``NUMREGBYTES``：
     所有暫存器的大小（以位元組為單位），這樣我們就能確保它們全部都能放進一個
     封包中。

-  ``BUFMAX``：
     GDB 讀入資料的緩衝區大小（以位元組為單位）。它必須大於 NUMREGBYTES。

-  ``CACHE_FLUSH_IS_SAFE``：
     如果呼叫 flush_cache_range 或 flush_icache_range 永遠是安全的，就設為 1。
     在某些架構上，由於我們讓其他 CPU 停留在等待模式，在 SMP 上呼叫這些函式可
     能不安全。

此外，還有下列供共用後端使用的函式，位於 ``kernel/kgdb.c``，除非標記為（可
選），否則必須由架構專屬的後端提供；若標記為（可選），在架構不需要提供專屬實作
的情況下，可能會使用預設函式。

該 API 在以下核心程式碼中：

include/linux/kgdb.h

kgdboc 內部機制
---------------

kgdboc 與 uart
~~~~~~~~~~~~~~

kgdboc 驅動程式其實是一個非常薄的驅動程式，它依賴底層的硬體驅動程式具有供 tty
驅動程式附加的「輪詢掛鉤」。在 kgdboc 最初的實作中，serial_core 被更改為公開一
個低階的 UART 掛鉤，用於在原子上下文中以輪詢模式讀寫單一字元。當 kgdb 向除錯器
發出 I/O 請求時，kgdboc 會叫用 serial core 中的一個回呼函式，而後者又會使用
UART 驅動程式中的回呼函式。

搭配 UART 使用 kgdboc 時，UART 驅動程式必須在 struct uart_ops 中實作兩個回呼函
式。``drivers/8250.c`` 中的範例::


    #ifdef CONFIG_CONSOLE_POLL
        .poll_get_char = serial8250_get_poll_char,
        .poll_put_char = serial8250_put_poll_char,
    #endif


與建立輪詢驅動程式有關的任何實作細節，都要使用
``#ifdef CONFIG_CONSOLE_POLL``，如上所示。請記住，輪詢掛鉤的實作方式必須能從原
子上下文中呼叫，並且必須在返回時還原 UART 晶片的狀態，這樣當除錯器分離時，系統
才能恢復正常。對於你考慮使用的任何一種鎖，都需要非常小心，因為在這裡失敗很可能
就表示要按下重置按鈕。

kgdboc 與鍵盤
~~~~~~~~~~~~~

kgdboc 驅動程式包含設定與所連接鍵盤通訊的邏輯。只有在核心設定中設定了
``CONFIG_KDB_KEYBOARD=y`` 時，鍵盤基礎設施才會編譯到核心中。

PS/2 類型鍵盤的主要輪詢鍵盤驅動程式位於 ``kernel/debug/kdb/kdb_keyboard.c``。
當 kgdboc 填入名為 :c:expr:`kdb_poll_funcs[]` 的陣列中的回呼函式時，這個驅動程
式就會掛接到 debug core。kdb_get_kbd_char() 是輪詢硬體以取得單一字元輸入的最上層
函式。

kgdboc 與 kms
~~~~~~~~~~~~~

kgdboc 驅動程式包含在你使用 ``kgdboc=kms,kbd`` 時，要求圖形顯示切換到文字環境
的邏輯，前提是你的視訊驅動程式具有 frame buffer 主控台和原子核心模式設定支援。

每次進入核心除錯器時，它都會呼叫 kgdboc_pre_exp_handler()，而後者又會呼叫虛擬
主控台層中的 con_debug_enter()。在恢復核心執行時，核心除錯器會呼叫
kgdboc_post_exp_handler()，而後者又會呼叫 con_debug_leave()。



致謝
====

下列人士對本文件有所貢獻：

1. Amit Kale <amitkale@linsyssoft.com>

2. Tom Rini <trini@kernel.crashing.org>

2008 年 3 月，本文件由下列人士完全重寫：

-  Jason Wessel <jason.wessel@windriver.com>

2010 年 1 月，本文件更新並納入 kdb。

-  Jason Wessel <jason.wessel@windriver.com>
