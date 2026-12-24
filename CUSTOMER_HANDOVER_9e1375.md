# RadioOS v6.108.9e1375 — What's new in your version

## Installing

- **Linux:** `cd ~/Downloads && unzip RadioOS-6.108.9e1375-linux.zip -d radiostation && bash radiostation/INSTALL.sh`
- **Windows 11:** run `RadioOS-6.108.9e1375-windows.msi`.
- **macOS:** `sudo installer -pkg RadioOS-6.108.9e1375-macos.pkg -target /` (unsigned: allow in Privacy & Security if installing from Finder).

**Is there anything to do?** No. Deploy and carry on.

## New in this release

- **Remote support display warning.** If the station's monitor is switched off or disconnected, Configure → Settings → System → Remote Support now shows a clear **No display detected** warning, unticks and disables **Desktop**, and explains that **Terminal** and **Files** still work. Support no longer gets a confusing desktop connection error when there is no active screen.
- **Remote support access checkboxes.** The Remote Support panel has **What support may access** tick boxes (Desktop, Terminal, Files) before you start a session or enable permanent access. RadioOS pre-authorises only what you tick — anything unticked is refused automatically and the allowed capabilities are shown in the active-session banner.
- **Larger Hardware Monitor gauges** — the live CPU, RAM, disk and temperature dials are larger so their labels have breathing room.

- **Built-in Remote Support (Configure → Settings → System → Remote Support).**
  - **One-off support session (default):** when our support team needs to help, start a temporary session from RadioOS. Nothing extra is downloaded or installed — the support agent ships with RadioOS and runs only for that session. An active-session banner stays at the top of every screen with an **End session** button; the session also closes itself after two hours (or when the service restarts).
  - **Permanent support access (optional):** if you prefer, enable permanent support access on the station. It installs the same bundled support agent as a service and can be switched off again at any time, which removes the service and closes the pairing.
  - **Your consent stays in force:** every desktop, terminal or file connection requires the pre-authorised tick boxes; anything not ticked is refused. Starting or stopping remote support is limited to administrators and technical users and is recorded in the audit log.
- **Security hardening on the licence service:** public validation access is locked down to the validation endpoints only; administrative licence routes are no longer reachable through the public validation path.

## Earlier in this series

- **9e1374** — Remote support pre-authorisation tick boxes; larger Hardware Monitor gauges.
- **9e1371** — Buy, renew and manage licence links in the app; clear VAT pricing; Network station-count pricing 3–10; invoice/payment history; clearer invoice notes.
- **9e1370** — Shorter download names: `RadioOS-<version>-<platform>` with no beta tag on consumer downloads.
- **9e1369** — Licence terms now name RadioOS Group trading as RadioOS with the Cheddar address.

## Nothing to re-enter

Your settings, library, schedules and licence key are untouched by this update. If you had no remote support agent installed before, there is nothing to remove — the old manual instructions are superseded by the built-in panel.
