# PC Privacy Spoofer

**Rotate common Windows identifiers that apps and networks use to fingerprint your PC — with automatic backup and one-click restore.**

PC Privacy Spoofer is a Windows 10/11 tool for reducing passive device tracking on machines you own. It changes software-level identifiers (MAC addresses, registry GUIDs, computer name, and related values) and saves your originals before anything is modified, so you can revert when you want.

Use it for legitimate privacy on your own hardware. Do not use it to evade access controls, impersonate other devices, or violate network or service policies.

---

## Features

- **Backup-first** — Original values are saved to `%USERPROFILE%\.pc-privacy-spoofer\backups\` before any change.
- **Selective spoofing** — Rotate everything at once, or pick MAC addresses, registry IDs, and/or computer name individually.
- **Restore from backup** — Revert to saved originals with a single action (CLI or GUI).
- **Status view** — See current identifiers, including network adapters and volume info (read-only).
- **GUI and CLI** — Graphical app for everyday use; command-line interface for scripting and automation.
- **Portable `.exe`** — Download a standalone executable from [Releases](https://github.com/theofficialryanborden-wq/pc-privacy-spoofer/releases); no Python install required.

---

## What it changes

| Identifier | Where it lives | Reboot needed |
|---|---|---|
| MAC address | Network adapter registry + adapter restart | No |
| MachineGuid | `HKLM\SOFTWARE\Microsoft\Cryptography` | No |
| HwProfileGuid | Hardware profile registry | No |
| ProductId | Windows NT CurrentVersion | No |
| SusClientId | Windows Update registry (if present) | No |
| Computer name | Multiple registry keys + `Rename-Computer` | **Yes** |

**Shown but not modified:** volume serial numbers and firmware-level IDs (SMBIOS/UEFI UUID, motherboard serial, CPU ID). Those require different tools and often carry higher risk.

---

## Download (recommended)

1. Open **[Releases](https://github.com/theofficialryanborden-wq/pc-privacy-spoofer/releases)**.
2. Download **`PC-Privacy-Spoofer.exe`** from the latest release.
3. Right-click → **Run as administrator** (required for spoof and restore).
4. Use the GUI to view identifiers, spoof selected items, or restore from backup.

Windows 10/11 only. Administrator privileges are required to apply or undo changes.

---

## GUI

The graphical interface lets you:

- Refresh and inspect current identifiers
- Choose which categories to spoof (MAC, registry IDs, computer name)
- Run **Spoof selected**, **Spoof everything**, or **Restore from backup**
- See whether the app is running elevated (admin required for changes)

Launch from source:

```powershell
$env:PYTHONPATH = ".\src"
python gui_launcher.py
```

Or after installing the package:

```powershell
privacy-spoofer-gui
```

---

## CLI quick start

Open **PowerShell as Administrator**:

```powershell
cd C:\path\to\pc-privacy-spoofer

# View current identifiers (read-only; admin not required)
$env:PYTHONPATH = ".\src"
python -m privacy_spoofer status

# Spoof everything (backs up originals first)
.\run.ps1 spoof --all

# Spoof only MAC addresses
.\run.ps1 spoof --mac

# Spoof only registry IDs
.\run.ps1 spoof --registry

# Spoof computer name only (reboot recommended afterward)
.\run.ps1 spoof --computer-name

# Restore from backup
.\run.ps1 restore
```

Helper script examples:

```powershell
.\run.ps1 list-adapters
.\run.ps1 spoof --mac --adapter "Intel"
.\run.ps1 restore --backup latest
```

Install as a command (optional):

```powershell
pip install -e .
privacy-spoofer status
privacy-spoofer spoof --all
privacy-spoofer restore
```

---

## Backup and restore

Before spoofing, the tool writes originals to:

```
%USERPROFILE%\.pc-privacy-spoofer\backups\latest.json
```

Subsequent spoofs merge into the same backup when keys overlap. Run **restore** (CLI or GUI) to revert. Keep this file if you plan to undo changes later.

---

## Requirements (from source)

- Windows 10/11
- Python 3.10+
- Administrator privileges for spoof and restore

---

## Limitations

- **Firmware identifiers** (SMBIOS/UEFI UUID, motherboard serial, CPU ID) are not changed.
- **Volume serial numbers** appear in status output but are not modified; changing them needs low-level disk tools and can risk data loss.
- Some applications cache identifiers — restart them or reboot after spoofing for full effect.
- Virtual network adapters are skipped when physical adapters are available.
- Changing identifiers may affect licensed software, domain membership, or Windows Update behavior.

---

## Build the executable

```powershell
.\build_exe.ps1
```

Requires Python with optional `build` dependencies (`pyinstaller`). Output is packaged for distribution via GitHub Releases.

---

## Legal and ethical use

Only run this on systems you own or are explicitly authorized to modify. Spoofing identifiers on networks or services you do not control may violate terms of service or local policy. You are responsible for how you use this tool.

For issues or help: theofficialryanborden@gmail.com
