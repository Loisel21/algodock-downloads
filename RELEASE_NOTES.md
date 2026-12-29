# AlgoDock 0.16.0

Windows setup with optional self-updates. Only the current setup is distributed; the portable application ZIP and superseded releases have been retired.

- Per-user Windows installation, Start menu shortcut and uninstall entry. No administrator access required.
- Optional updates: Update now or Remind me tomorrow. The 24-hour reminder survives app restarts.
- Automatic checks at startup and every six hours; manual check in Settings → Application updates.
- Verified setup download, graceful app exit, unattended installation and automatic restart with the same profile. MT5 stays open.
- Installation and uninstall preserve the data profile and SET files. Other running AlgoDock instances and parallel setup sessions block installation.

First migration from 0.15.0: exit AlgoDock from its tray and run AlgoDock-Setup.exe once. Later updates can be accepted inside the app. Existing profile data and custom SET paths remain supported. Read UPDATE_GUIDE.txt before installing. The setup is not yet code-signed; Windows may show an unknown-publisher prompt.

Validation: 274 Windows Python tests, 73 web tests, packaged EXE checks, native installation/update/restart/profile tests and data-preserving uninstall passed. Upstream commit: 383cc0ea3c47865aa150f0892b19198a90d15505.
