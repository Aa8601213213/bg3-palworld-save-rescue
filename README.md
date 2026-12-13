# BG3 & Palworld Save Rescue Kit v1.0

[![Download Free (Name Your Own Price) on itch.io](https://img.shields.io/badge/Download_on_itch.io-Free_%2F_Name_Your_Own_Price-FA5C5C?style=for-the-badge&logo=itchdotio&logoColor=white)](https://yjynkiaw.itch.io/bg3-palworld-save-rescue)

> **Official Download (Free / Name Your Own Price on itch.io):** [https://yjynkiaw.itch.io/bg3-palworld-save-rescue](https://yjynkiaw.itch.io/bg3-palworld-save-rescue)  
> Portable Windows build is hosted exclusively on **itch.io** ($0 or optional donation to support development). No GitHub binary attachments.

![BG3 & Palworld Save Rescue Kit v1.0](./poster_en.png)

> **100% Local File-Level Rescue | Zero Memory Read / Zero Injection | Forced Verified ZIP Auto-Backup Before Every Write**

Save hundreds of hours of progress from sudden crashes, corrupted save headers, broken Honour Mode flags, or Palworld GUID mismatches. Every single repair action automatically creates a verified ZIP snapshot in the **Backup Vault** first so you can roll back 100% byte-for-byte anytime.

## Download (Free Portable Windows EXE)

- **itch.io Page (Free / Name Your Own Price on itch.io):** [BG3 & Palworld Save Rescue Kit v1.0 on itch.io](https://yjynkiaw.itch.io/bg3-palworld-save-rescue)

- Includes **Built-in Demo Saves** so you can safely test all 5 rescue workflows and Time-Machine rollback before touching real saves.

## Baldur's Gate 3 Rescue Modules

1. **Honour Mode Time-Machine & Wipe Revival**
   - Schedule 10-minute automatic clean Honour snapshots to prevent overwrite on exit.
   - Safely clears disqualified Honour Mode flags in `profile8.lsf` after creating an automatic backup.

2. **"1,193,044 Hours" Grey Save Head-Swap**
   - Validates `.lsv` (LSPK header), `SaveInfo.json`, and `meta.lsf`.
   - Grafts healthy header metadata from a working template save onto a corrupted/grey save without touching your main story progress.

3. **Steam Achievement & Mod Residue Cleaner**
   - Parses `modsettings.lsx` (XML) and your `Mods` folder to locate third-party remnants that silently disable Steam achievements or stall loading at 0%.
   - Archives `.pak` files and cleans XML entries reversibly.

## Palworld Rescue Modules

4. **Forced Time-Machine & Hidden Official Backup Revival**
   - Pairs hidden `backup\world` and `backup\local` folders into a clear timeline for lossless one-click recovery after crashes, plus optional 10-minute auto-backup.

5. **Crash / Migration GUID Mismatch Character Rescue**
   - Inspects `Players\*.sav` headers (`GVAS` / `PlZ` / `PlM`; refuses unknown/corrupted formats for safety).
   - Safely migrates your veteran character save onto the newly generated empty character GUID with byte verification.

## Safety Guarantee

- **Process Conflict Guard**: Warns and refuses to write while BG3 or Palworld is running.
- **Forced Backup Vault**: Every write operation creates a verified ZIP snapshot first with one-click byte-for-byte **Time-Machine Restore**.
- **Zero memory reading / zero DLL injection** - Windows 10 / Windows 11 (64-bit) portable single `.exe`.
