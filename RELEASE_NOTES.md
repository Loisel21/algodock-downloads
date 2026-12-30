# AlgoDock 0.16.2

Fresh readable MT5 parameter names in the web editor, with a clear save workflow.

- Live reads now return validated MT5 display names from the same SET export as the current values. Stale saved labels are not attached to a fresh read.
- The web editor shows the MT5 name first and the internal SET key beneath it. Search accepts either name. Duplicate display names retain independent internal parameter identities.
- Missing or invalid name metadata falls back to the internal key. Late read responses for a previous selection, connection, closed editor or superseded read are ignored.
- Typing creates unsaved edits in the current browser page. It does not save to MT5. Choose Read from MT5, edit New value, Preview changes, then Confirm and apply to demo accounts. The final confirmation rechecks the target and current values, applies the change, reads it back and saves a verified SET snapshot and history on your VPS.

Update through Settings → Application updates → Check for updates → Update now, then reload the portal and choose Read from MT5. The portal frontend has also been updated. The installer preserves settings and SET paths, keeps MT5 running and restarts AlgoDock.

Validation: 283 Windows Python tests, 5 additional native tests on a non-input desktop, 88 portal tests, MCP integration, desktop UI scaling, packaged application startup and installer/install/update/restart/data-preserving-uninstall checks passed. The deployed portal copy passed 75 tests. Browser preview infrastructure was unavailable; the editor's visual appearance was not browser-verified. Published save guidance was checked in the production page DOM. Real target MT5 compatibility should still be verified on a demo account.

Tested upstream commit: f19ca36240b4d3bed1a5aa8efc1d429fee4ac224. Upstream workflow run: 52749717409. Merged upstream commit: 2de88961b8d323cd9dab459d47abca608dea0f85.
