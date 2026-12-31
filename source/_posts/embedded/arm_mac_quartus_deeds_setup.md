---
title: "Installing Deeds and Quartus Prime 25.1 on Apple Silicon Mac (Parallels VM)"
date: 2026-12-30 22:00:00
published: true
comments: true
lang: en
mathjax: false
toc: true
categories:
  - Embedded Systems
tags:
  - FPGA
  - Quartus
  - DE10-Lite
description: Troubleshooting the silent crash of Altera's qinst.exe installer under Windows 11 ARM64 on Apple Silicon Mac, and setting up Deeds, Quartus Prime Lite 25.1, and driverless macOS flashing via openFPGALoader.
---

For digital logic teaching and embedded hardware labs, **Deeds** (a schematic-level digital circuit simulator) and **Quartus Prime** paired with the **Terasic DE10-Lite (MAX 10)** board form a compact and practical workflow.

On an **Apple Silicon (M-series) Mac** running **Windows 11 ARM64** inside **Parallels Desktop**, however, installing Quartus Prime 25.1 is rarely a straightforward next-next-finish process. This post documents the **"double-clicking the installer does nothing"** issue I encountered, the three-step diagnostic workflow that pinpointed the root cause, and a reliable installation and flashing setup that avoids kernel driver hacks on ARM Windows.

## Environment

- **Host Machine**: Apple Silicon Mac (ARM64)
- **Virtual Machine**: Parallels Desktop running Windows 11 ARM64 (Build 26200)
- **Target Software**:
  - Deeds (digital logic and circuit simulator suite)
  - Intel / Altera Quartus Prime Lite Edition 25.1std (free edition)
- **Target Hardware**: Terasic DE10-Lite (Intel MAX 10 `10M50DAF484C7G`)

## Installing Deeds: Which Application to Use

Deeds installs cleanly in Windows 11 ARM64 by running the standard `.exe` installer. Once installed, three similarly named applications appear in the Start Menu:

- **`Deeds-McE` (Micro-Computer Emulator)**: Assembly and microcomputer architecture simulator.
- **`Deeds-FsM` (Finite State Machine Simulator)**: Dedicated state-diagram editor and simulator.
- **`Deeds-DcS` (Digital Circuit Simulator)**: Schematic capture, real-time logic simulation, and FPGA project export.

{% asset_img 01_deeds_start_menu.png Deeds applications in the Windows Start Menu %}

> **Note:** For drawing logic schematics, running functional simulations, and exporting Quartus projects to the DE10-Lite, you only need **`Deeds-DcS`**.

## Troubleshooting Quartus Prime 25.1: Silent Installer Failure

### The Symptom

To save virtual disk space, I initially downloaded the lightweight online self-extracting installer (SFX) recommended on the Altera download page: `qinst-lite-windows-25.1std-1129.exe` (~33–40 MB).

{% asset_img 02_altera_sfx_download.jpg Altera download page highlighting the lightweight SFX installer %}

After copying it into the Windows VM, **double-clicking the installer produced no visible response at all**—no window, no error dialog, and no extraction progress bar.

### Step-by-Step Diagnosis

Rather than guessing or reinstalling the VM, I ran three targeted checks from the simplest cause to the deepest:

#### 1. Rule Out Shared Paths and File Permissions

I moved the `.exe` out of the Parallels macOS shared folder (`\\Mac\Home\...`) into a clean local ASCII path (`C:\QuartusTemp\`), verified in the file's **Properties → Security** tab that the current user had full read/execute permissions and that the file was not blocked, and tried **Run as administrator**. It still exited silently.

{% asset_img 03_local_path_permissions.png Local ASCII path and Windows file security permissions %}

#### 2. Verify Windows Version and Visual C++ Redistributables

Because Quartus is an x64 binary running through Microsoft's ARM64 emulation layer, missing C++ runtimes are a common suspect. After confirming the Windows build in the terminal, I checked **Settings → Apps → Installed apps** for `Visual C++`.

{% asset_img 04_vcpp_redistributables.png Installed Microsoft Visual C++ Redistributables in Windows 11 ARM64 %}

Both x64 and x86 versions of **Microsoft Visual C++ v14 Redistributable** (along with older 2012/2008/2005 packages) were already present, ruling out missing runtimes.

#### 3. Pinpoint the Crash in Windows Event Viewer

Press `Win + X`, open **Event Viewer**, and navigate to **Windows Logs → Application**. A series of red **`Application Error` (Event ID 1000)** entries matched every single launch attempt:

{% asset_img 05_event_viewer_list.png Event Viewer listing repeated Application Error entries for qinst %}

Opening an entry revealed the exact failure:

{% asset_img 06_event_viewer_detail.png Event Viewer details showing qinst.exe crashing with heap corruption 0xc0000374 %}

- **Faulting application**: `qinst.exe` (extracted to `Temp\RarSFX0\quartus\bin64\qinst.exe`)
- **Faulting module**: `ntdll.dll`
- **Exception code**: `0xc0000374` (Heap Corruption)

### Root Cause

The Windows 11 ARM64 VM environment itself is completely healthy. The crash is caused by a compatibility bug in Altera's newer online bootstrapper (`qinst.exe`) under Windows 11 ARM64 x64 emulation, where initialization immediately triggers heap corruption and terminates silently.

## Working Solution: Offline Installation via Individual Files

Since only the `qinst.exe` bootstrapper is broken, the fix is to bypass it completely and install directly from the **Individual Files** tab.

### 1. Download Only the Two Required Files

On the Quartus Prime Lite 25.1 download page, switch to the **`Individual Files`** tab and download just two items:

1. **Quartus Prime Lite main installer**: `QuartusLiteSetup-25.1std.0.1129-windows.exe` (~1.6 GB)
2. **MAX 10 device support**: `max10-25.1std.0.1129.qdz` (for the DE10-Lite board)

{% asset_img 07_quartus_individual_files.png Altera Individual Files tab with QuartusLiteSetup and MAX 10 device support %}

> **Warning:** Make sure you download `max10-...qdz`, not `max-...qdz` (which targets older MAX II/V families).

### 2. Run the Installer from a Clean Local Directory

Delete the crashing `qinst` file, place both downloaded files together in `C:\QuartusTemp\`, and double-click `QuartusLiteSetup-25.1std.0.1129-windows.exe`.

The classic installation wizard launches normally, automatically detects the `max10` `.qdz` archive in the same directory, and installs cleanly to the default ASCII installation path.

### 3. Skip All Windows Drivers on the Final Screen

Windows 11 ARM64 cannot natively load Quartus's x64 kernel-mode USB-Blaster drivers without disabling driver signature enforcement or risking instability. Instead, use a clean split workflow: **design and compile inside Windows, then flash directly from macOS using `openFPGALoader`**.

On the final installation screen, uncheck all drivers and background JTAG services:

| Final Installer Option | Setting |
| --- | --- |
| `Install USB Blaster / II / III driver` | Unchecked |
| `Install UART FTDI driver` | Unchecked |
| `Install JTAG Server as a Windows service...` | Unchecked |
| `Create shortcuts on Desktop` | Checked |
| `Launch Quartus Prime Lite Edition` | Checked |

{% asset_img 08_quartus_finish_options.png Default Quartus Prime Lite completion screen before unchecking the driver and JTAG Server options %}

Click **Finish**. If Quartus prompts for a license on first launch, select the middle option—**`Run the Quartus Prime software`**—to start the free Lite Edition without a license file.

## Summary

Setting up Quartus Prime 25.1 on an Apple Silicon Mac comes down to three practical rules:

1. **Check Event Viewer before guessing**: Silent `.exe` failures almost always leave an Event ID `1000` trace.
2. **Bypass `qinst.exe`**: Download `QuartusLiteSetup` and the specific `.qdz` device archive from **Individual Files** instead of the online SFX installer.
3. **Keep USB flashing on macOS**: Skip the x64 Windows USB-Blaster drivers, export an `.svf` file from Quartus Programmer, and program the DE10-Lite natively from macOS with `openFPGALoader`.

In the follow-up tutorial, we put this entire toolchain to work on real hardware: [Deeds-DcS + Quartus Prime 25.1 + DE10-Lite: End-to-End Lab Guide](/2026/12/31/embedded/deeds_quartus_de10lite_guide/).
