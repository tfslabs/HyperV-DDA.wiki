> :warning:
>
> This tool is still under review **(Phase 1/3)**, and not ready for production environment.

# Hyper-V DDA GUI

[![CodeQL](https://github.com/tfslabs/dda-gui/actions/workflows/github-code-scanning/codeql/badge.svg)](https://github.com/tfslabs/dda-gui/actions/workflows/github-code-scanning/codeql)

Hyper-V DDA GUI provides the Graphical User Interface for deploying Discrete Device Assignment on Hyper-V server.

It also handles WMI remote connection, allowing administrator to remotely deployment DDA on server without complex Powershell scripts.

## Original Contributors

| Contributor | Description |
| -- | -- |
| [shiroinekotfs](https://github.com/shiroinekotfs) | Original developer of Hyper-V DDA |
| [anhvlt-2k6](https://github.com/anhvlt-2k6) | Original developer of Hyper-V DDA |

## Proceeding actions in Discrete Device Assignment

## Usage

### Main Window

![Hyper-V DDA GUI Main Window](./img/1.png)

The main window of Hyper-V DDA GUI gives basic operations:

* The navigation bar includes all tools that administrators need to assign/unassign devices from the host to the VM.
* The list of Virtual Machines present on the host, and devices that are assigned to each of them.
* Quick action buttons and a status bar

### Managing external computers

> :warning:
>
> By default, Hyper-V DDA GUI will automatically connect **locally**, if Hyper-V is enabled on the system. If Hyper-V is not present, you can still manage other computers.

![Managing external computers](./img/2.png)

To connect and manage the license of external computers (such as Windows Server Core), you can go to **File > Connect to Another Computer**.

A small dialog will display to prompt for the target computer. You can go to the computer name, specify the user name, and password.

### Check for Assignable Device (important)

![Check for Assignable Device](./img/3.png)

To check which devices are ready for assignment, go to **Hyper-V Service > Check for Assignable Devices** or the button right on the main menu **Check for Assignable Devices**.

Once the dialog appears, click on the button **Check for Devices**, and the app will start checking for assignable devices.

### Add a device

> :warning:
>
> * Make sure your **selected VM is stopped** and turn off `Automatic Stop Action`
> * The target device **should be idle, but not disabled**.
> * Please check if the device is on the list of [Assignable devices](#check-for-assignable-device-important)

![Add a device](./img/4.png)

The dialog will be frozen for a moment (to let the app scans for PCI devices), then it will appear a list of PCI devices.

### Remove a device

> :warning:
>
> Make sure the **selected VM is stopped** and **the device is idle**

![Remove a device](./img/5.png)

If you have a device that already mounted into a virtual machine, and want it mount back to the host device, click the button **Remove Device** or **DDA > Remove Device**.

### Copy device address or device instance path (For advanced users)

If you have a device that already mounted into a virtual machine, and want to copy its instance path (or device address), click the button **Copy Device Address** or **DDA > Copy Device Address**

### Change MMIO Space

> :warning:
>
> * Low MMIO is ["size, in megabytes, of the first MMIO gap for a virtual machine"](https://learn.microsoft.com/en-us/windows/win32/hyperv_v2/msvm-virtualsystemsettingdata#:~:text=from%20CIM_VirtualSystemSettingData.-,LowMmioGapSize,-Data%20type%3A), while High MMIO is ["size of the High (above 4GB) Memory-Mapped IO Gap in MB"](https://learn.microsoft.com/en-us/windows/win32/hyperv_v2/msvm-virtualsystemsettingdata#:~:text=10%2C%20version%201709.-,HighMmioGapSize,-Data%20type%3A)
> * **Low MMIO** must be in **range from 128 to 3584 (MB)** and **High MMIO** must **larger than 4096 (MB)**
> * Make sure selected VM is **Stopped**

![Change MMIO Space](./img/6.png)

To change the MMIO space, select a VM, and go to **DDA > Change Memory Space**. A dialog will appear for you to enter values.

### Change Guest Control Cache Type

> :warning:
>
> * Make sure selected VM is **Stopped**

To Enable/Disable guest control cache type, select a device, and go to **DDA > Change VM Cache Types**. A diaglog will appear if you want enable this feature for the virtual machine or not.

![Change Guest Control Cache Type](./img/7.png)

### Remove All Assigned Devices (For advanced users)

> :warning:
>
> * All virtual machines should be stopped.
> * Once confirmed for all device removal, unassigned (device in pool but no VM attached with it) and assigned devices are removed from Hyper-V PCIP pool, and all mounted into the host.

In case of you having a device that is assigned but it does not appear anywhere in the system, you can try **Remove All Assigned Devices** in the main menu or in **DDA > Remove All Assigned Devices**

### Check for Hyper-V service status

In **Hyper-V Service > Check Hyper-V Status**, you can view which Hyper-V service are running and not running. From that, you can investigate more about problems on the Hyper-V host.

## Limitation

Discrete Device Assignment itself can only be used on Windows Server 2016 and later. Also, since this is the feature exclusively on Windows Server, Windows 10/11 may not be used.
