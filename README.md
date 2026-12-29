# AlgoDock downloads

[Download the latest Windows setup](https://github.com/Loisel21/algodock-downloads/releases/latest/download/AlgoDock-Setup.exe) · [Release notes and checksums](https://github.com/Loisel21/algodock-downloads/releases/latest)

Only the current Windows setup is distributed here. Superseded releases and portable application ZIP downloads are removed. Application source code remains in a separate private repository. GitHub's automatically generated source archives contain only this distribution repository's instructions/workflow, not the private application source.

Install setup once after exiting AlgoDock from its tray. Later updates are optional inside the app: Update now or Remind me tomorrow. Checks run at startup and every six hours; postponed reminders return after 24 hours, including after app restarts.

Program files default to `%LOCALAPPDATA%\Programs\AlgoDock`; settings and default SETs remain in `%LOCALAPPDATA%\AlgoDock`. Custom SET paths are preserved. Setup/update/uninstall do not erase your data profile. MT5 stays open during an app update.

Read UPDATE_GUIDE.txt before installing. The setup is not yet code-signed. For a VPS move, export/import a settings + SET backup, install MT5/EAs separately, review paths and pair the new VPS. Backups contain private EA settings; do not upload them to this public repository.
