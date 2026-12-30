# AlgoDock 0.16.1

Removes the active-input-desktop dependency from the MT5 control adapter and web operations.

- Chart activation verifies the exact MDI child and posts F7 to that chart window, without moving the mouse, taking foreground focus or injecting global keyboard input.
- Web scans and changes no longer open the desktop scan overlay or force AlgoDock into the foreground.
- SET exports and input descriptions remain available when screenshots cannot be captured. Screenshot coverage is explicitly marked incomplete in that case.
- Existing account, process, chart, fresh-value, preview and pending-order ownership checks remain in place.
- MT5 and AlgoDock must keep running in the same signed-in Windows session with compatible privileges. Logging off and cross-session service control are unsupported.

Update from the packaged application through Settings → Application updates → Check for updates → Update now. The installer preserves the profile and SET paths, keeps MT5 running and restarts AlgoDock after installation. Update approval remains opt-in.

Validation: 279 Windows Python tests, 5 additional native tests on a never-activated desktop, 80 portal tests, MCP integration, UI scaling checks, packaged application startup, installer/update/restart checks and data-preserving uninstall passed. Native fixtures verify Windows mechanisms; verify the target MT5 build with a demo account and disconnected RDP before relying on unattended control.

Tested upstream commit: d4532c8c8f6c30f70c3263c9dd373defed2a72fb. Upstream workflow run: 52743231465. Merged upstream commit: ff8fd1b6017a99df932c7e40adf37a9b16e503fd.
