问题
====

-   如何使用DSP
    -   Bare Metal : 直接使用，速度快，开发工作量大，适合简单任务。
    -   RTOS：易于开发，可以调度管理。

-   如何使用多核DSP
-   如何协调多核ARM与多核DSP
-   如何保证安全性
-   如何调试
-   如何易于编程

编程模型
========

-   RPC 方式：ARM上运行程序，在需要DSP加速的地方通过RPC方式调用DSP运行。
    -   DSP可以反向RPC到ARM吗？

-   AMP 方式：多核独立运行RTOS，由ARM调度任务给多核DSP
-   DSP 程序的编译，存贮和运行方式

存储模型
========

-   SMMU：支持
    -   多个DSP使用同一个context（同一个page
        table即看到的是同一块物理地址空间）。类似与SMP方式，可以将一个大任务用多个core完成。
    -   每个DSP使用自己的context（不同page table）

-   Onchip L2 SRAM 的管理使用。
-   local memory: DSP DTCM
-   DMA
    -   DSP DMA
    -   add-on DMA for external to external DMA transfer
    -   system DMA: ARM only

调试
====

-   JTAG
-   Debug framework through ARM (may through network)

DSP OS
======

-   FreeRTOS
    -   OS从TCM中挪出，尽量让运行的程序落在PTCM中提高性能
    -   是否需要以及如何使用特权级别:
        分解出service的kernel和用户部分API接口库
    -   出错保护：是否以及如何使用CEVA的region保护（参考M7做法？）
    -   低功耗等待和唤醒机制
    -   CEVA使用一个主DSP调度其他DSP。我们可以用ARM做调度，各DSP运行相同的一个OS代码段。
    -   快速的任务切换（需要多任务吗，本质上一个DSP的TCM资源有限，很可能不能支持多个任务跑，context
        switch TCM是不明智的）
    -   提高存储分配malloc速度

-   Enea OSE ck
    -   [LINX High-Performance Interprocess
        Communications](http://www.enea.com/Embedded-hub/documents/Interprocess-Communication/Enea-LINX/),
        ([Source Code](https://sourceforge.net/projects/linx))

API
===

-   DMA Driver
-   CSL driver
-   多核通信或RPC调用API

Linux Driver
============

TODO

Links
============
* [libv4l2cam](https://code.google.com/archive/p/libv4l2cam/)
* [OpenMP in Embedded Systems](http://www.openmp.org/wp-content/uploads/OMP-Embedded-Systems-booth-sc16.pdf)
* [Embedded Multicore Building Blocks](https://embb.io/)