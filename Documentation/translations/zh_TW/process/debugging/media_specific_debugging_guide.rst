.. SPDX-License-Identifier: GPL-2.0

.. include:: ../../disclaimer-zh_TW.rst

:Original: Documentation/process/debugging/media_specific_debugging_guide.rst

========================
媒體子系統中的除錯與追蹤
========================

本文件是對媒體子系統中的裝置驅動程式除錯，以及從使用者空間對這些驅動程式除錯的
起點和查閱資料。

.. contents::
    :depth: 3

一般除錯建議
------------

一般建議請見 Documentation/translations/zh_TW/process/debugging/index.rst 。

以下各節介紹其中一些你可以使用的工具。

dev_debug 模組參數
------------------

每個視訊裝置都提供 ``dev_debug`` 參數，可以讓你更深入了解背後的 IOCTL::

  # cat /sys/class/video4linux/video3/name
  rkvdec
  # echo 0xff > /sys/class/video4linux/video3/dev_debug
  # dmesg -wH
  [...] videodev: v4l2_open: video3: open (0)
  [  +0.000036] video3: VIDIOC_QUERYCAP: driver=rkvdec, card=rkvdec,
  bus=platform:rkvdec, version=0x00060900, capabilities=0x84204000,
  device_caps=0x04204000

完整文件請見
:ref:`driver-api/media/v4l2-dev:video device debugging`

dev_dbg() / v4l2_dbg()
----------------------

這是兩種除錯列印敘述，分別專用於裝置和 v4l2 子系統。除非它們對問題調查具有長期
價值，否則請避免把它們加入你最終提交的版本中。

一般性的概覽請見
Documentation/translations/zh_TW/process/debugging/driver_development_debugging_guide.rst
的「printk() 及其相關函式」一節。

- 兩者有什麼不同？

  - v4l2_dbg() 在底層使用 v4l2_printk()，而後者又直接使用 printk()，因此無法用
    動態除錯來控制
  - dev_dbg() 可以用動態除錯來控制
  - v4l2_dbg() 具有更專屬於媒體子系統的前綴格式，而 dev_dbg 只標示驅動程式名稱
    和該日誌的位置

動態除錯
--------

一種依你的需求精簡除錯輸出的方法。

一般建議請見
Documentation/translations/zh_TW/process/debugging/userspace_debugging_guide.rst
的「動態除錯」一節。

以下是一個範例，它會啟用該檔案中所有可用的 pr_debug()::

  $ alias ddcmd='echo $* > /proc/dynamic_debug/control'
  $ ddcmd '-p; file v4l2-h264.c +p'
  $ grep =p /proc/dynamic_debug/control
   drivers/media/v4l2-core/v4l2-h264.c:372 [v4l2_h264]print_ref_list_b =p
   "ref_pic_list_b%u (cur_poc %u%c) %s"
   drivers/media/v4l2-core/v4l2-h264.c:333 [v4l2_h264]print_ref_list_p =p
   "ref_pic_list_p (cur_poc %u%c) %s\n"

Ftrace
------

核心內部的追蹤器，可以追蹤靜態預先定義的事件、函式呼叫等。對於在不更改核心的情
況下對問題除錯，以及理解子系統的行為，都非常有用。

一般建議請見
Documentation/translations/zh_TW/process/debugging/userspace_debugging_guide.rst
的「Ftrace」一節。

DebugFS
-------

這個工具讓你可以把驅動程式的內部值傾印到自訂檔案系統中的檔案，或透過這些檔案修
改內部值。

一般建議請見
Documentation/translations/zh_TW/process/debugging/driver_development_debugging_guide.rst
的「DebugFS」一節。

Perf 與替代工具
---------------

用來在執行中的系統上測量各種統計資料，以診斷問題的工具。

一般建議請見
Documentation/translations/zh_TW/process/debugging/userspace_debugging_guide.rst
的「Perf 與替代工具」一節。

媒體裝置的範例：

收集某個解碼工作的統計資料：（這個範例是在使用 rkvdec 編解碼器驅動程式的
RK3399 SoC 上，搭配 `fluster 測試套件 <https://github.com/fluendo/fluster>`__
執行的）::

  perf stat -d python3 fluster.py run -d GStreamer-H.264-V4L2SL-Gst1.0 -ts
  JVT-AVC_V1 -tv AUD_MW_E -j1
  ...
  Performance counter stats for 'python3 fluster.py run -d
  GStreamer-H.264-V4L2SL-Gst1.0 -ts JVT-AVC_V1 -tv AUD_MW_E -j1 -v':

         7794.23 msec task-clock:u                     #    0.697 CPUs utilized
               0      context-switches:u               #    0.000 /sec
               0      cpu-migrations:u                 #    0.000 /sec
           11901      page-faults:u                    #    1.527 K/sec
       882671556      cycles:u                         #    0.113 GHz                         (95.79%)
       711708695      instructions:u                   #    0.81  insn per cycle              (95.79%)
        10581935      branches:u                       #    1.358 M/sec                       (15.13%)
         6871144      branch-misses:u                  #   64.93% of all branches             (95.79%)
       281716547      L1-dcache-loads:u                #   36.144 M/sec                       (95.79%)
         9019581      L1-dcache-load-misses:u          #    3.20% of all L1-dcache accesses   (95.79%)
 <not supported>      LLC-loads:u
 <not supported>      LLC-load-misses:u

    11.180830431 seconds time elapsed

     1.502318000 seconds user
     6.377221000 seconds sys

可用的事件和指標取決於你所執行的系統。

錯誤檢查與 panic 分析
---------------------

各種核心設定選項，可以增強 Linux 核心的錯誤偵測能力，代價是效能降低。

一般建議請見
Documentation/translations/zh_TW/process/debugging/driver_development_debugging_guide.rst
的「KASAN、UBSAN、lockdep 與其他錯誤檢查工具」一節。

用 v4l2-compliance 驗證驅動程式
-------------------------------

要驗證驅動程式是否遵循 v4l2 API，可以使用 v4l2-compliance 工具，它是 `v4l_utils
<https://git.linuxtv.org/v4l-utils.git>`__
的一部分；v4l_utils 是一套用來與媒體子系統搭配運作的使用者空間工具。

要查看（並檢查）詳細的媒體拓撲，請使用::

  v4l2-compliance -M /dev/mediaX --verbose

你也可以用下列命令，對媒體拓撲中參照的所有裝置進行完整的相容性檢查::

  v4l2-compliance -m /dev/mediaX

對視訊接收問題除錯
------------------

在驅動程式中實作 vidioc_log_status：它可以把目前的狀態記錄到核心日誌中。它由
v4l2-ctl --log-status 呼叫。由於視訊訊號來自外部（因此無法預測），這對視訊接收
（TV/S-Video/HDMI 等）的問題除錯非常有用。對攝影機感測器輸入則比較沒那麼有用，
因為你可以控制攝影機感測器的行為。

通常你可以直接指派預設值::

  .vidioc_log_status  = v4l2_ctrl_log_status,

但你也可以建立自己的回呼函式，來產生自訂的狀態日誌。

你可以在 cobalt 驅動程式中找到範例
（`drivers/media/pci/cobalt/cobalt-v4l2.c <https://elixir.bootlin.com/linux/v6.11.6/source/drivers/media/pci/cobalt/cobalt-v4l2.c#L567>`__）。

**Copyright** ©2024 : Collabora
