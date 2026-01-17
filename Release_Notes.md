::: {.row}
::: {.col-sm-12 .col-lg-4}
[Release Notes for]{.small} **X-CUBE-NFC12 Software for STM32**
===============================================================

Copyright © 2022 STMicroelectronics\

[![ST logo](_htmresc/st_logo.png)](https://www.st.com){.logo}

Purpose
=======

The **X-CUBE-NFC12** software package is an expansion for STM32Cube.
This software provides drivers running on STM32 for ST25R300 device. It
is built on top of STM32Cube software technology that ease portability
across different STM32 micro-controllers. This Expansion Firmware is
built over the X-NUCLEO-NFC12A1 Expansion Board. This Expansion Board
can be plugged on the Arduino UNO R3 connectors of any STM32 Nucleo
board. The user can mount the ST Morpho connectors if required. The
Expansion Board can be easily stacked in order to evaluate different
devices with NFC communication.

The expansion is built on STM32Cube software technology to ease
portability across different STM32 microcontrollers.

X-CUBE-NFC12 software features:
===============================

-   Complete middleware to build applications using the ST25R300
    High-end NFC reader IC

-   Easy portability across different MCU families, thanks to STM32Cube

-   Free, user-friendly license terms

Examples implementation available on board X-NUCLEO-NFC12A1 plugged on
top of one NUCLEO board

NUCLEO-L476RG nucleo development board

NUCLEO-G0B1RE nucleo development board

NUCLEO-C071RB nucleo development board

The figure below shows the firmware architecture:
![](_htmresc/X-CUBE-NFC12_components.png)

Here is the list of references to user documents:

-   [Getting
    Started](https://www.st.com/resource/en/user_manual/getting-started-with-the-xcubenfc12.pdf)
    : Getting started with the X-CUBE-NFC12 High-end NFC reader IC
    software expansion for STM32Cube
-   [STM32Cube](http://www.st.com/stm32cube) : STM32Cube
-   [STM32 Nucleo boards](http://www.st.com/stm32nucleo) : STM32 Nucleo
    boards
:::

::: {.col-sm-12 .col-lg-8}
Update History
==============

::: {.collapse}
V1.0.0 / 23-May-2025

<div>

Main Changes
------------

### First release {#first-release-alpha-release-beta-release-maintenance-release-patch-release-product-update-maintenance-release-and-product-update-component-release}

The X-CUBE-NFC12 expansion software package comes with a rich set of
examples running on STMicroelectronics boards, organized by board and
provided with preconfigured projects for the main supported toolchains.
This is the 1st release.

Contents
--------

The components flagged by "[]{.icon-st-update}" have changed since the
previous release. "[]{.icon-st-add}" are new.

  Name                                                                     Version                 Document
  ------------------------------------------------------------------------ ----------------------- -------------------------------------------------------------------------
  Getting started with the X-CUBE-NFC12 software expansion for STM32Cube   1.0.0[]{.icon-st-add}   [PDF](Documentation\STMicroelectronics.X-CUBE-NFC12_GettingStarted.pdf)
  X-CUBE-NFC12 API Description                                             1.0.0[]{.icon-st-add}   [CHM](Documentation\X-CUBE-NFC12.chm)

  : Documentation\

  Name                                                     Version                 Document
  -------------------------------------------------------- ----------------------- -------------------------------------------------------------------------------------
  NUCLEO-L476RG\\Applications\\NFC12A1\_PollingTagDetect   1.0.0[]{.icon-st-add}   [Read Me](Projects\NUCLEO-L476RG\Applications\NFC12A1_PollingTagDetect\readme.html)
  NUCLEO-G0B1RE\\Applications\\NFC12A1\_PollingTagDetect   1.0.0[]{.icon-st-add}   [Read Me](Projects\NUCLEO-G0B1RE\Applications\NFC12A1_PollingTagDetect\readme.html)
  NUCLEO-C071RB\\Applications\\NFC12A1\_PollingTagDetect   1.0.0[]{.icon-st-add}   [Read Me](Projects\NUCLEO-C071RB\Applications\NFC12A1_PollingTagDetect\readme.html)

  : Projects\

  Name               Version                     Document
  ------------------ --------------------------- ------------------------------------------------------------
  NDEF Middlewares   1.6.0                       [Release Note](Middlewares\ST\ndef\Release_Notes.html)
  RFAL Middlewares   4.0.2 []{.icon-st-update}   [Release Note](Middlewares\ST\rfal\Doc\Release_Notes.html)

  : Middlewares\

Drivers\

Name

</div>
:::
:::
:::

Version

Document

BSP NFC12A1

V1.0.0

[release notes](Drivers\BSP\NFC12A1\Release_Notes.html)

Component Driver ST25R500

V1.0.0

[release notes](Drivers\BSP\Components\ST25R500\Release_Notes.html)

STM32L4xx CMSIS

V1.7.4

[release notes](Drivers\CMSIS\Device\ST\STM32L4xx\Release_Notes.html)

STM32L4xx HAL

V1.13.5

[release notes](Drivers\STM32L4xx_HAL_Driver\Release_Notes.html)

BSP STM32L4xx\_NUCLEO

V2.1.8

[release notes](Drivers\BSP\STM32L4xx_Nucleo\Release_Notes.html)

STM32G0xx CMSIS

V1.4.4

[release notes](Drivers\CMSIS\Device\ST\STM32G0xx\Release_Notes.html)

STM32G0xx HAL

V1.4.6

[release notes](Drivers\STM32G0xx_HAL_Driver\Release_Notes.html)

BSP STM32G0xx\_NUCLEO

V1.1.2

[release notes](Drivers\BSP\STM32G0xx_Nucleo\Release_Notes.html)

STM32C0xx CMSIS

V1.3.0

[release notes](Drivers\CMSIS\Device\ST\STM32C0xx\Release_Notes.html)

STM32C0xx HAL

V1.4.0

[release notes](Drivers\STM32C0xx_HAL_Driver\Release_Notes.html)

BSP STM32C0xx\_NUCLEO

V1.1.0

[release notes](Drivers\BSP\STM32C0xx_Nucleo\Release_Notes.html)

  Name       Version                                       Document
  ---------- ------------------------- -------------------------------------------------
  Projects   V1.0.0 []{.icon-st-add}    [release note URL](Projects\Release_Notes.html)

  : Projects\

Known Limitations
-----------------

-   The Firmware doesn\'t work with secure microcontroller

Known Issues
------------

-   N/A.

Important Hardware Additional Information
-----------------------------------------

-   N/A.

Development Toolchains and Compilers
------------------------------------

-   IAR Embedded Workbench for ARM (EWARM) toolchain V9.60.3 + STLink/V2
-   RealView Microcontroller Development Kit (MDK-ARM) toolchain
    V5.38.0 + ST-LINK/V2
-   Integrated Development Environment for STM32 (STM32CubeIDE)
    V1.18.1 + ST-LINK

Supported Devices and Boards
----------------------------

-   NUCLEO-L476RG: STM32 Nucleo-64 development board with STM32L476RG
    MCU, supports Arduino and ST morpho connectivity
    \[[NUCLEO-L476RG](https://www.st.com/content/st_com/en/products/evaluation-tools/product-evaluation-tools/mcu-mpu-eval-tools/stm32-mcu-mpu-eval-tools/stm32-nucleo-boards/nucleo-l476rg.html)\]
-   NUCLEO-G0B1RE: STM32 Nucleo-64 development board with STM32G0B1RE
    MCU, supports Arduino and ST morpho connectivity
    \[[NUCLEO-G0B1RE](https://www.st.com/content/st_com/en/products/evaluation-tools/product-evaluation-tools/mcu-mpu-eval-tools/stm32-mcu-mpu-eval-tools/stm32-nucleo-boards/nucleo-g0b1re.html)\]
-   NUCLEO-C071RB: STM32 Nucleo-64 development board with STM32C071RB
    MCU, supports Arduino and ST morpho connectivity
    \[[NUCLEO-C071RB](https://www.st.com/content/st_com/en/products/evaluation-tools/product-evaluation-tools/mcu-mpu-eval-tools/stm32-mcu-mpu-eval-tools/stm32-nucleo-boards/nucleo-c071rb.html)\]
-   X-NUCLEO-NFC12A1: NFC card reader expansion board based on ST25R300
    device
    \[[X-NUCLEO-NFC12A1](https://www.st.com/en/ecosystems/x-nucleo-nfc12a1.html)\]

Backward Compatibility
----------------------

None

Dependencies
------------

None

For complete documentation on **X-CUBE-NFC12** , visit:
[www.st.com](https://www.st.com/en/embedded-software/x-cube-nfc12.html)

This release note uses up to date web standards and, for this reason,
should not be opened with Internet Explorer but preferably with popular
browsers such as Google Chrome, Mozilla Firefox, Opera or Microsoft
Edge.
