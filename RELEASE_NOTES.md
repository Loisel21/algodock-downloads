# AlgoDock 0.16.4

The signed-in web dashboard automatically connects paired online VPS. Reload the portal after updating.

- Two connection attempts at a time; failed connections retry with increasing delay. Offline VPS do not block dashboard interaction.
- Existing connections in other tabs/devices are respected. Use Take over connection only when you want to move control.
- After five minutes in the background, connections close once active operations finish. Returning to the dashboard validates your sign-in and reconnects.
- Server ownership leases are bound to your browser session and dashboard. Heartbeats never extend the fixed 15-minute control grant; idle connections reauthorize. Expired/revoked sessions lose control.
- Parameter drafts survive connection loss and VPS switching within the open page. Read from MT5 again before applying; externally changed inputs require a choice before previewing retained edits. Lost changes are never automatically resent.
- Drafts stay in page memory. Logout, closing or reloading the page clears them. Accounts, pairing, credentials, SET storage and running MT5 terminals are preserved.

Update on each VPS through Settings → Application updates → Check for updates → Update now, then reload the web dashboard. Keep AlgoDock running and paired on each VPS.

Validation: 289 Windows Python tests, 5 additional native tests on a non-input desktop, 101 portal tests, MCP integration, UI scaling, packaged application startup and installer/install/update/restart/data-preserving-uninstall checks passed. Live multi-VPS testing in the user's signed-in dashboard was not performed; browser preview infrastructure was unavailable.

Tested upstream commit: 10d3c5b33174a43906f2d5e66819498f0f02cb09. Upstream workflow run: 52763834491. Merged upstream commit: 724c4e0d499292e4e44dee5a2e70bdfa43726dd0.
