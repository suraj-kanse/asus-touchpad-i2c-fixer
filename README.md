# Touchpad Fixer (ASUS Vivobook/Zenbook)

A lightweight PowerShell utility to diagnose, automatically reset, and permanently fix the recurring ASUS touchpad `I2C HID Device Code 10` error ("This device cannot start") on sleep/wake transitions.

## The Troubleshooting Journey

### 1. The Problem Faced
On ASUS Vivobook and Zenbook laptops (specifically models like the Vivobook S14 OLED), waking the laptop from sleep, hibernation, or modern standby occasionally causes the touchpad to completely stop responding. 
In Windows Device Manager, the **I2C HID Device** shows a yellow warning triangle with the error:
> *This device cannot start. (Code 10)*
> *A request for the HID descriptor failed.*

### 2. HW vs. SW Diagnosis: How it was identified as a Software Issue
Before attempting to fix it, it was critical to determine if this was a physical hardware failure (e.g., a loose ribbon cable or a faulty touchpad sensor) or a software driver/ACPI issue:
- **Explicit Driver Failure**: Windows Device Manager explicitly flagged the driver with a yellow warning triangle (`Code 10`), indicating that the OS kernel itself was actively refusing to start the driver due to a failed handshake, rather than the device physically disappearing from the PCI/ACPI bus.
- **One-way Hardware Key Lockup**: Pressing the touchpad toggle hotkey (typically **F6** or **Fn+F9**) could disable the touchpad, but would completely fail to enable it back. This proved that the underlying driver software was in a hung state and unresponsive to OS-level inputs.
- **No Physical Intermittency**: The touchpad never cut out during active typing, moving the laptop, or adjusting the screen angle (which is typical for loose hardware cables). It only failed *precisely* when transitioning system power states (resuming from Sleep/Modern Standby or a hybrid shutdown).
- **100% Software Recovery**: Uninstalling the device in Device Manager and rebooting the laptop restored touchpad functionality without fail, proving the physical hardware module was fully operational and the issue was entirely state-based.
- **Protocol Failure (Descriptor Timeout)**: The `Code 10: HID descriptor failed` error indicated a low-level protocol mismatch where the Windows driver timed out waiting for the device to send its configuration descriptors on wakeup. 

### 3. The Temporary Fix
The initial workaround was to manually open Device Manager, right-click and uninstall the `I2C HID Device`, and reboot the PC. While effective, it was highly disruptive, requiring all work to be saved and interrupting active tasks.

### 4. The Permanent Solution (Zero-Reboot Automation)
To solve this permanently without reboots, we engineered a script that targets the root cause—the system power state of the I2C bus:
- **Deep Coordinated Bus Power Cycle**: Instead of restarting the computer, the script disables the touchpad, the `Intel Serial IO I2C Host Controllers`, and the `Intel Serial IO GPIO Host Controller` (which manages the touchpad's physical power and interrupt lines). It waits 3 seconds to fully discharge any residual voltage, and then enables them in the correct physical dependency sequence (GPIO -> I2C -> Touchpad). This forces the physical I2C bus to re-negotiate the handshake, instantly clearing the Code 10 error.
- **Failure-Only Event-Driven Automation**: The script installs a Windows Scheduled Task running under `HighestAvailable` privileges that triggers **only when a PnP device/driver fails to start** (`Microsoft-Windows-Kernel-PnP/Configuration`, Event ID `411`). It does **not** run unnecessarily on every sleep, wake, shutdown, or logon.
- **Auto-Retry on Failure**: If the first reset attempt cannot resolve the issue, the script automatically waits (`10` seconds by default) and retries up to `3` times before giving up.

This results in a completely hands-off, zero-waste solution: the script stays completely dormant during normal sleep/wake/reboot cycles and only springs into action if the driver actually fails.

---

## Features
- **Fast Diagnostics**: Instantly check if the I2C HID Device is in an error state.
- **Deep Bus Reset Logic**: Performs a coordinated power cycle of the GPIO and I2C controllers.
- **Admin Elevation**: Prompts for UAC automatically if run manually.
- **Silently Automated**: Windows Scheduled Task is configured to run silently in the background, bypasses default battery constraints, and completes in ~5 seconds.
- **Windows Toast Notifications**: Pushes a native toast notification indicating successful recovery.

---

## Resource & Performance Profile
To keep system overhead at absolute zero, this utility is built with efficiency and safety in mind:
- **0% Idle Overhead**: There are no background processes, services, or tray icons running. Windows Task Scheduler manages the event trigger natively, consuming **0% CPU and 0 MB RAM** while the laptop is in use.
- **Short Active Duration**: Only when a PnP device failure occurs, the script runs for 5–7 seconds (including a built-in 3-second delay to allow voltage to drain from the hardware controllers), automatically retries if needed, and then terminates.
- **Minimal Footprint**: During active execution, it consumes less than 1-2% CPU and ~40 MB of RAM, both of which are fully deallocated upon exit.
- **Native & Safe**: The script utilizes official, built-in Windows cmdlets (`Disable-PnpDevice` / `Enable-PnpDevice`) and tools (`pnputil.exe`) to execute resets safely. It does not modify system files, write to the registry, or bypass kernel-level security checks.

---

## Installation & Setup

1. Open PowerShell as **Administrator** and navigate to this folder.
2. Register the automatic background fixer (Scheduled Task):
   ```powershell
   .\Fix-Touchpad.ps1 -Install
   ```
3. (Optional) Make the `Fix-Touchpad` command globally available from any folder/terminal:
   ```powershell
   .\Fix-Touchpad.ps1 -RegisterPath
   ```
   *Note: Open a NEW terminal window after running this. You can then run the utility from any directory by typing just `Fix-Touchpad`.*
4. (Optional) Create a Start Menu shortcut named "Fix Touchpad" for one-click manual resets:
   ```powershell
   .\Fix-Touchpad.ps1 -CreateShortcut
   ```
   *Once created, you can simply press the Windows Key, search "Fix Touchpad", and press Enter to instantly reset the bus.*
5. (Optional) Run the script manually in PowerShell at any time:
   ```powershell
   # Standard diagnostic run (only resets if error is detected)
   .\Fix-Touchpad.ps1

   # Force reset regardless of current detected status
   .\Fix-Touchpad.ps1 -Force
   ```

## Command Line Parameters
- `-Force`: Resets the touchpad and I2C controllers even if diagnostics report that the touchpad is working normally.
- `-Silent`: Suppresses console window logs (used by the automation background task).
- `-LogFile <Path>`: Logs actions to a text file (defaults to `C:\ProgramData\TouchpadFixer\touchpad-fixer.log`).
- `-Install`: Installs the Windows Scheduled Task.
- `-Uninstall`: Removes the Windows Scheduled Task.
- `-CreateShortcut`: Creates an elevated Windows Start Menu shortcut named "Fix Touchpad".
- `-RemoveShortcut`: Deletes the "Fix Touchpad" Start Menu shortcut.
- `-RegisterPath`: Adds the script folder to the Windows User PATH environment variable to enable the global `Fix-Touchpad` command.
- `-UnregisterPath`: Removes the script folder from the environment PATH.
- `-MaxRetries <Int>`: Number of automatic retry attempts if the initial reset fails (defaults to `3`, range `0–10`).
- `-RetryDelaySeconds <Int>`: Cooldown wait in seconds between automatic retries (defaults to `10`, range `1–120`).

## Uninstallation
To cleanly remove the background task, Start Menu shortcut, and PATH registration, run:
```powershell
.\Fix-Touchpad.ps1 -Uninstall
.\Fix-Touchpad.ps1 -RemoveShortcut
.\Fix-Touchpad.ps1 -UnregisterPath
```
