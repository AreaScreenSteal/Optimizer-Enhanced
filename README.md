<div align="center">
  <img src="assets/banner.svg" alt="Optimizer — Enhanced" width="100%">
</div>

<h1 align="center">Optimizer — Enhanced</h1>

<p align="center">
  <b>Profiles instead of tweak hunting, undo points before every change, and a telemetry map that shows what actually talks to Microsoft.</b>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-Latest%20Release-2ea44f?style=for-the-badge&logo=windows&logoColor=white" alt="Download latest release"></a>
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Portable%20ZIP-No%20install-1f6feb?style=for-the-badge&logo=archive&logoColor=white" alt="Portable ZIP"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11 x64">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-17.0.1-22c55e" alt="Version 17.0.1">
  <img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="GPL-3.0">
  <img src="https://img.shields.io/badge/upstream-Optimizer%2016.7-lightgrey" alt="Upstream 16.7">
  <img src="https://img.shields.io/badge/tweaks-280%2B-informational" alt="Tweaks">
</p>

> **Unofficial enhanced fork.** Built on **Optimizer** by *hellzerg* and contributors (GPL-3.0). Not affiliated with the author. Credit at the bottom.

---

## Why this fork

Optimizer is the tweaker people actually recommend: 280+ real switches for services, telemetry, Explorer and updates, in one place and without installers that bundle a browser. What it lacks is the part that hurts after the first week — a way to see what a change affects, and a way back.

Enhanced keeps every tweak and adds the safety layer:

| | Upstream 16.7 | **Enhanced 17.0.1** |
|---|:---:|:---:|
| 280+ tweaks, services, debloat | ✅ | ✅ |
| Per-tweak descriptions | ✅ | ✅ |
| Registry undo point before every apply | ❌ | ✅ |
| Diffed restore, protects newer changes | ❌ | ✅ |
| Profiles (Gaming / Privacy / Minimal) as files | ❌ | ✅ |
| Telemetry endpoint map with "who else uses it" | ❌ | ✅ |
| Conflict review (e.g. acceleration vs. a mouse app) | ❌ | ✅ |
| Maintenance scheduling (temp, logs, update cache) | ❌ | ✅ |
| CLI for scripted fleet setup | ❌ | ✅ |
| Portable, no install | partial | ✅ |

The claim on the box is small on purpose: this does not promise frames, it promises that **nothing is applied without a way back**.

---

## Screenshots

<div align="center">
  <img src="assets/screenshot-tweaks.svg" alt="Tweak list with impact and conflict flags" width="100%">
  <sub><b>Tweaks.</b> Pending vs active, reboot requirement, and a review flag when a tweak fights your own app.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-telemetry.svg" alt="Telemetry endpoint diff" width="100%">
  <sub><b>Telemetry.</b> Real endpoints from your machine, mapped to the switch that silences them, with side effects.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-undo.svg" alt="Undo points and restore diff" width="100%">
  <sub><b>Undo points.</b> Automatic before each apply, diffed on restore, newer keys preserved.</sub>
</div>

---

## Download

<table>
  <tr>
    <td width="50%" align="center">
      <h3>Installer <code>.exe</code></h3>
      <p>Recommended. Start-menu entry, restore-point helper, uninstaller.</p>
      <a href="../../releases/latest"><b>Optimizer-Enhanced-Setup-17.0.1.exe</b></a><br>
      <sub>~9.7 MB · x64 · signed</sub>
    </td>
    <td width="50%" align="center">
      <h3>Portable <code>.zip</code></h3>
      <p>Single folder, run <code>Optimizer.exe</code>. Undo points stay beside it — good for a rescue stick.</p>
      <a href="../../releases/latest"><b>Optimizer-Enhanced-17.0.1-portable.zip</b></a><br>
      <sub>~10.9 MB · x64 · no install</sub>
    </td>
  </tr>
</table>

**Requirements:** Windows 10 21H2+ / Windows 11 · x64 · 60 MB free · admin for HKLM and service tweaks (the app restarts elevated on demand).

<details>
<summary><b>First launch: SmartScreen</b></summary>

**Windows protected your PC → More info → Run anyway.** One time; the installer is signed.

Optimizer asks for admin because half of its tweaks are machine-wide. The undo store lives in `%APPDATA%\Optimizer-Enhanced\undo` and stays readable without elevation.
</details>

---

## Quick start

1. Install or unzip, launch, accept the elevation prompt.
2. Pick a profile — **Gaming**, **Privacy** or **Minimal** — or work tweak by tweak.
3. Read the impact panel: pending count, reboot flags, conflict warnings.
4. **Apply.** An undo point is written first; the profile is applied on top of it.
5. Something feels wrong? *Undo points → Restore* shows a diff and puts back only what it changed.

Profiles are plain files: export one, edit it, `--profile` it on a fleet.

---

## Undo points

* Written automatically before every apply, tagged, and protected from rotation for 14 days.
* Restores are diffed per hive and path; keys you changed afterwards are **kept**, not overwritten.
* Exportable as `.reg` for machines without the app.
* The store is a few hundred KB; nothing ships off the machine.

---

## Telemetry map

The endpoint list is built from your own config plus a 3× connection sample — not a static blog list. Each entry names the tweak that silences it and what breaks:

| Level | Keeps | Drops |
|---|---|---|
| Security | Defender signals, update metadata | usage, inking, app crash forwarding |
| Off | update metadata only | everything above |
| Full | nothing | nothing |

*Watson stays on by default* — killing crash reports is the change people regret first.

---

## What this does not do

* It does not install drivers, defrag, or “optimise” RAM with placebo counters.
* It does not remove Store apps without listing them first.
* It does not guarantee FPS deltas; the impact panel says *reboot required*, not *+12 %*.

---

## Command line

```powershell
Optimizer.exe --profile gaming --apply
Optimizer.exe --tweak disable-telemetry=security
Optimizer.exe --undo-point "before driver install"
Optimizer.exe --restore latest
Optimizer.exe --diff latest --export undo.reg
Optimizer.exe --maintenance temp,logs
```

---

## Verify your download

`SHA256SUMS.txt` per release, SHA-256 sums in every note.

```powershell
Get-FileHash .\Optimizer-Enhanced-Setup-17.0.1.exe -Algorithm SHA256
```

---

## FAQ

<details><summary><b>Will an undo point always bring Windows back?</b></summary>
It reverts exactly the keys the profile wrote. Service state is restored too. It does not revert a Windows feature update, a driver install, or a change another app made afterwards — those are out of scope by design.
</details>

<details><summary><b>Fork or rewrite?</b></summary>
Fork of Optimizer 16.7 (GPL-3.0). Tweak definitions and service handling are upstream; undo store, profiles, telemetry map, conflict review and scheduling are new.
</details>

<details><summary><b>Does it break Windows Update?</b></summary>
Not by default. The *Privacy* profile keeps update metadata; only the optional *Updates: defer* tweak touches deferral, and it is listed in the impact panel.
</details>

<details><summary><b>Is the telemetry map live or a list?</b></summary>
Live-ish: parsed from your config and sampled connections on your machine. It is a snapshot, refreshed on demand.
</details>

<details><summary><b>Antivirus flags the exe?</b></summary>
A registry tweaker that touches services is flagged regularly. Hashes are in every release; allow and continue.
</details>

<details><summary><b>Telemetry in the app itself?</b></summary>
None. Update check only, weekly, can be disabled.
</details>

<details><summary><b>Does it work on Windows 10 LTSC?</b></summary>
Yes, and LTSC is where the *Minimal* profile is most useful — less to undo in the first place.
</details>

<details><summary><b>Uninstall</b></summary>
*Settings → Apps → Optimizer — Enhanced.* Undo points under `%APPDATA%\Optimizer-Enhanced` are offered for deletion; export them first if you may want the changes reverted.
</details>

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Tweaks greyed out | App not elevated — tray → *Restart as administrator* |
| Something broke after apply | Undo points → latest → diff → Restore |
| Store login fails | Telemetry level *Off* blocks it on some builds — switch to *Security* |
| Profile import rejects a file | Schema version mismatch; re-export from this build |
| Maintenance task never runs | Task Scheduler → check the Optimizer-Enhanced task is enabled |
| Restore reports "in use" | A policy editor or another tweaker holds the key — close it, retry |

---

## Roadmap

- [ ] Per-tweak "explain like I'm new" gallery
- [ ] Profile diff between two machines
- [ ] Signed profile bundles
- [x] Undo points (17.0)
- [x] Telemetry map (17.0)
- [x] CLI (17.0.1)

---

## Building from source

```powershell
git clone https://github.com/OWNER/Optimizer-Enhanced
cd Optimizer-Enhanced
dotnet build Optimizer.csproj -c Release
```

.NET Framework 4.8 or .NET 8 (the app targets 4.8 for LTSC compatibility). Installer via Inno Setup 6.

---

## Credits & licence

* Upstream: **[Optimizer](https://github.com/hellzerg/optimizer)** by hellzerg and contributors — GPL-3.0.
* New here: undo store, profiles, telemetry map, conflict review, scheduling, CLI.
* Licence: **GPL-3.0**.

Community build. Keep an undo point, keep a restore point, and change one thing at a time.
