# MDReady — downloads

Installers for **MDReady**, a free offline tool that reads an SAP material master
export and reports what will break before a migration.

**[Download the latest version](../../releases/latest)**

The proper home for it, with what it checks and what it does with your data, is
**[burlesystems.co.uk/mdready.html](https://burlesystems.co.uk/mdready.html)**.

## What this repository is

Installers only. This exists because a 69 MB file has to be served from somewhere,
and release assets are the right place for it.

The source is not public. MDReady is free to use, including commercially, but it is
not open source — see the licence shown during installation.

## Before you install

- **Windows 10 or 11, 64-bit.** Nothing else is needed. The application carries its
  own copy of Microsoft .NET, so no runtime has to be installed and no permission has
  to be requested from anybody.
- **No administrator rights.** It installs into your own user profile, adds no
  services and changes no system settings.
- **Windows will warn you.** The installer is not code-signed yet, so SmartScreen
  shows "Windows protected your PC". Click *More info*, then *Run anyway*. If you
  would rather not, that is a reasonable position and we would rather you took it.

## What it does with your data

Nothing leaves your machine. There is no network code in the application — no
telemetry, no update check, no licence check. Your export is read into memory,
analysed, and shown to you. The only file it ever writes is the PDF report, and only
when you ask for it.

Don't take that on trust: disconnect from the network and run it. Everything works
exactly the same.

The full detail is at [burlesystems.co.uk/security.html](https://burlesystems.co.uk/security.html).

---

Burle Systems · Leeds, UK · rodrigo@burlesystems.co.uk

Independent and not affiliated with SAP SE. SAP is a trademark of SAP SE.
