![TUTK Logo](Readme_image002.jpg)

# IOTC Platform Ver: 14W42P1_RC3 — Release Package

> Copyright (c) 2010 by Throughtek Co., Ltd. All Rights Reserved.

This package contains all the necessary modules for using the **TUTK IOTC platform**. For convenient reference, this package is divided into two major parts as described below.

---

## Part 1 – Reference

* **[Basic concept](./UserManual/Concept/index.htm)**  
  Describes the basic architecture and terminology used in the TUTK IOTC platform to help users quickly become familiar with the draft concept.
* **[Flow chart](./UserManual/FlowChart/index.htm)**  
  Contains diagrams demonstrating the generic flow charts of devices and clients in the TUTK IOTC platform, alongside pseudo code explaining how devices and clients join the platform.
* **[API reference guide](./UserManual/APIRefGuide/index.htm)**  
  Provides a complete and comprehensive reference of each API, structure, and error code when programming for the TUTK IOTC platform.  
  *(Note: If a security warning appears when opening this HTML file locally in Internet Explorer, enable **"Allow active content to run in files on My Computer"** in the browser's security settings.)*
* **[AV Module Reference of Service Type](./UserManual/AVModule/ServiceType/index.htm)**  
  Defines service types for the AV server in the AV module. Manufacturers can also define custom service types for their AV servers and clients.
* **[AV Module Reference of AV IO Control](./UserManual/AVModule/AVIOControl/index.htm)**  
  Provides a reference of TUTK-defined AV IO Control commands in the AV module. Manufacturers can also define custom AV IO Controls.

---

## Part 2 – Implementation

### 1. Header Files (`./Include/`)
This folder contains the header files of the TUTK IOTC platform:

| Header File | Purpose |
| :--- | :--- |
| **`IOTCAPIs.h`** | Type definitions and function declarations of the IOTC module. Should be included in all IOTC platform-related programs. |
| **`RDTAPIs.h`** | Type definitions and function declarations of the Reliable Data Transfer (**RDT**) module for reliable data transfer between device and client. |
| **`AVAPIs.h`** | Type definitions and function declarations of the Audio / Video (**AV**) module for streaming multimedia from device to client. |

---

### 2. Library Files (`./Lib/`)
To provide broad portability, the TUTK IOTC platform supports multiple platforms and toolchains. The corresponding precompiled libraries are located in the directories below:

#### Mobile & Desktop Platforms

| Platform | Configuration | Directory |
| :--- | :--- | :--- |
| **Android** | — | `./Lib/Android` |
| **iOS** | — | `./Lib/iOS` |
| **macOS** | — | `./Lib/MAC` |
| **Windows** | Windows 32-bit | `./Lib/Windows/Win32` |
| **Windows** | Windows 64-bit | `./Lib/Windows/x64` |

#### Linux Architectures (`./Lib/Linux/`)
<details>
<summary><strong>Click to expand all 75 supported Linux configurations</strong></summary>

| Configuration | Directory |
| :--- | :--- |
| `Arm_2518C_4.4.1` | `./Lib/Linux/Arm_2518C_4.4.1` |
| `Arm_AIT8455P_4.4.1` | `./Lib/Linux/Arm_AIT8455P_4.4.1` |
| `Arm_AML8726M3_4.6` | `./Lib/Linux/Arm_AML8726M3_4.6` |
| `Arm_ASC8850_4.3.5` | `./Lib/Linux/Arm_ASC8850_4.3.5` |
| `Arm_BCM4709_4.8.3` | `./Lib/Linux/Arm_BCM4709_4.8.3` |
| `Arm_FSL_4.4.4` | `./Lib/Linux/Arm_FSL_4.4.4` |
| `Arm_IMAPx15_4.7.3` | `./Lib/Linux/Arm_IMAPx15_4.7.3` |
| `Arm_Mozart385s_4.3.5` | `./Lib/Linux/Arm_Mozart385s_4.3.5` |
| `Arm_X41_4.8.2` | `./Lib/Linux/Arm_X41_4.8.2` |
| `Arm7_Ti8168_4.3.3` | `./Lib/Linux/Arm7_Ti8168_4.3.3` |
| `Arm9_380_4.6.3` | `./Lib/Linux/Arm9_380_4.6.3` |
| `Arm9_A5S55_4.6.1` | `./Lib/Linux/Arm9_A5S55_4.6.1` |
| `Arm9_AK3918_4.4.1` | `./Lib/Linux/Arm9_AK3918_4.4.1` |
| `Arm9_AML8723M3_4.6` | `./Lib/Linux/Arm9_AML8723M3_4.6` |
| `Arm9_AT91SAM9G45_4.5.1` | `./Lib/Linux/Arm9_AT91SAM9G45_4.5.1` |
| `Arm9_DM365_3.4.3` | `./Lib/Linux/Arm9_DM365_3.4.3` |
| `Arm9_DM365_4.2.0` | `./Lib/Linux/Arm9_DM365_4.2.0` |
| `Arm9_EPN7530X_4.5.2` | `./Lib/Linux/Arm9_EPN7530X_4.5.2` |
| `Arm9_GM8120_3.4.1` | `./Lib/Linux/Arm9_GM8120_3.4.1` |
| `Arm9_GM8120_3.4.6` | `./Lib/Linux/Arm9_GM8120_3.4.6` |
| `Arm9_GM8126_4.4.0` | `./Lib/Linux/Arm9_GM8126_4.4.0` |
| `Arm9_GM8126_4.4.7` | `./Lib/Linux/Arm9_GM8126_4.4.7` |
| `Arm9_GM8161_3.4.4` | `./Lib/Linux/Arm9_GM8161_3.4.4` |
| `Arm9_GM8161_3.4.6` | `./Lib/Linux/Arm9_GM8161_3.4.6` |
| `Arm9_GM8181_3.4.3` | `./Lib/Linux/Arm9_GM8181_3.4.3` |
| `Arm9_Hi3512_3.4.3` | `./Lib/Linux/Arm9_Hi3512_3.4.3` |
| `Arm9_Hi3512_4.4.1` | `./Lib/Linux/Arm9_Hi3512_4.4.1` |
| `Arm9_Hi3515_3.4.3` | `./Lib/Linux/Arm9_Hi3515_3.4.3` |
| `Arm9_Hi3515A_4.4.1` | `./Lib/Linux/Arm9_Hi3515A_4.4.1` |
| `Arm9_Hi3516_4.4.1` | `./Lib/Linux/Arm9_Hi3516_4.4.1` |
| `Arm9_Hi3518_4.4.1` | `./Lib/Linux/Arm9_Hi3518_4.4.1` |
| `Arm9_Hi3520A_4.4.1` | `./Lib/Linux/Arm9_Hi3520A_4.4.1` |
| `Arm9_Hi3520D_4.4.1` | `./Lib/Linux/Arm9_Hi3520D_4.4.1` |
| `Arm9_Hi3521_4.4.1` | `./Lib/Linux/Arm9_Hi3521_4.4.1` |
| `Arm9_Hi3531_4.4.1` | `./Lib/Linux/Arm9_Hi3531_4.4.1` |
| `Arm9_Hi3531Libc_4.4.1` | `./Lib/Linux/Arm9_Hi3531Libc_4.4.1` |
| `Arm9_Hi3535_4.4.1` | `./Lib/Linux/Arm9_Hi3535_4.4.1` |
| `Arm9_Hi3716C_4.4.1` | `./Lib/Linux/Arm9_Hi3716C_4.4.1` |
| `Arm9_jiakeX_4.4.1` | `./Lib/Linux/Arm9_jiakeX_4.4.1` |
| `Arm9_N32903_4.2.1` | `./Lib/Linux/Arm9_N32903_4.2.1` |
| `Arm9_N32905U1DN_4.2.1` | `./Lib/Linux/Arm9_N32905U1DN_4.2.1` |
| `Arm9_N32905U1DN_4.4.1` | `./Lib/Linux/Arm9_N32905U1DN_4.4.1` |
| `Arm9_Q1X_4.2.3` | `./Lib/Linux/Arm9_Q1X_4.2.3` |
| `Arm9_S3C2440_4.1.2` | `./Lib/Linux/Arm9_S3C2440_4.1.2` |
| `Arm9_Ti365_4.2.0` | `./Lib/Linux/Arm9_Ti365_4.2.0` |
| `Arm9_Ti8107_4.3.3` | `./Lib/Linux/Arm9_Ti8107_4.3.3` |
| `Arm9_trident_4.5.2` | `./Lib/Linux/Arm9_trident_4.5.2` |
| `Arm11_A5S66_4.6.1` | `./Lib/Linux/Arm11_A5S66_4.6.1` |
| `Arm11_BCM2835_4.5.1` | `./Lib/Linux/Arm11_BCM2835_4.5.1` |
| `Arm11_BCM2835_4.8.3` | `./Lib/Linux/Arm11_BCM2835_4.8.3` |
| `Arm11_CLFSX_4.4.1` | `./Lib/Linux/Arm11_CLFSX_4.4.1` |
| `Arm11_IMAPx210_4.5.4` | `./Lib/Linux/Arm11_IMAPx210_4.5.4` |
| `Arm11_SSD1935_3.4.6` | `./Lib/Linux/Arm11_SSD1935_3.4.6` |
| `Arm11_SSD1937_4.3.2` | `./Lib/Linux/Arm11_SSD1937_4.3.2` |
| `Arm926EJS_X_4.2.1` | `./Lib/Linux/Arm926EJS_X_4.2.1` |
| `Armv5TE_FH8755_4.4.0` | `./Lib/Linux/Armv5TE_FH8755_4.4.0` |
| `Armv5TE_GM8139_4.4.0` | `./Lib/Linux/Armv5TE_GM8139_4.4.0` |
| `Armv7_TCC8925_4.4.1` | `./Lib/Linux/Armv7_TCC8925_4.4.1` |
| `Armv7a_C2200_4.5.4` | `./Lib/Linux/Armv7a_C2200_4.5.4` |
| `Armv7a_Hi8107_4.4.6` | `./Lib/Linux/Armv7a_Hi8107_4.4.6` |
| `Mips_AR9331_4.3.3` | `./Lib/Linux/Mips_AR9331_4.3.3` |
| `Mips_AR9331_4.6.3` | `./Lib/Linux/Mips_AR9331_4.6.3` |
| `Mips_BCM7424B2_4.5.3` | `./Lib/Linux/Mips_BCM7424B2_4.5.3` |
| `Mips_MST6i78_4.3.2` | `./Lib/Linux/Mips_MST6i78_4.3.2` |
| `Mips_MST6i98_4.3.2` | `./Lib/Linux/Mips_MST6i98_4.3.2` |
| `Mips_MT7620A_3.4.2` | `./Lib/Linux/Mips_MT7620A_3.4.2` |
| `Mips_RalinkRT3352_3.4.2` | `./Lib/Linux/Mips_RalinkRT3352_3.4.2` |
| `Mips_RalinkRT5350_3.4.2` | `./Lib/Linux/Mips_RalinkRT5350_3.4.2` |
| `Mips_RalinkRTF5350_3.4.2` | `./Lib/Linux/Mips_RalinkRTF5350_3.4.2` |
| `Mips_Realtek8196C_3.4.6` | `./Lib/Linux/Mips_Realtek8196C_3.4.6` |
| `Mips_Realtek8196D_4.4.5` | `./Lib/Linux/Mips_Realtek8196D_4.4.5` |
| `Mips_Realtek8196E_3.4.6` | `./Lib/Linux/Mips_Realtek8196E_3.4.6` |
| `Mips_Realtek8197D_4.4.5` | `./Lib/Linux/Mips_Realtek8197D_4.4.5` |
| `Unicore_SEP6200_4.4.2` | `./Lib/Linux/Unicore_SEP6200_4.4.2` |
| `x64` | `./Lib/Linux/x64` |
| `x86` | `./Lib/Linux/x86` |
| `x86_TS269HX_4.5.1` | `./Lib/Linux/x86_TS269HX_4.5.1` |
| `x86_X1000_4.7.2` | `./Lib/Linux/x86_X1000_4.7.2` |

</details>

---

### 3. Sample Codes (`./Sample/`)
Three types of sample codes demonstrate the **IOTC**, **RDT**, and **AV** modules (plus **P2PTunnel**) across multiple platforms:

| Module | Platform | Directory |
| :--- | :--- | :--- |
| **IOTC** | Android | `./Sample/Android/Sample_IOTCAPIs` |
| **IOTC** | Linux | `./Sample/Linux/Sample_IOTCAPIs` |
| **IOTC** | Windows | `./Sample/Win32/Sample_IOTCAPIs` |
| **IOTC** | 8051 | `./Sample/ASIX8051_220` |
| **RDT** | Android | `./Sample/Android/Sample_RDTAPIs` |
| **RDT** | Linux | `./Sample/Linux/Sample_RDTAPIs` |
| **RDT** | Windows | `./Sample/Win32/Sample_RDTAPIs` |
| **RDT** | iOS | `./Sample/iOS/Sample_RDTAPIs` |
| **AV** | Android | `./Sample/Android/Sample_AVAPIs_Cleint`<br>`./Sample/Android/Sample_AVAPIs_Server` |
| **AV** | Linux | `./Sample/Linux/Sample_AVAPIs` |
| **AV** | Mac | `./Sample/MAC/Sample_AVAPIs` |
| **AV** | Windows | `./Sample/Win32/Sample_AVAPIs_Client` |
| **AV** | iOS | `./Sample/iOS/Sample_AVAPIs` |
| **P2PTunnel** | Android | `./Sample/Linux/Sample_RDTAPIs/Sample_P2PTunnelAPIs` |
| **P2PTunnel** | Linux | `./Sample/Linux/Sample_P2PTunnel` |
| **P2PTunnel** | Mac | `./Sample/MAC/Sample_P2PTunnelAPIs` |
| **P2PTunnel** | Windows | `./Sample/Win32/Sample_P2PTunnel` |
| **P2PTunnel** | iOS | `./Sample/iOS/Sample_P2PTunnelAPIs` |
