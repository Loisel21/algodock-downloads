# AlgoDock 0.16.3

Fix MT5 display-name capture for empty separator inputs and presentation-only group rows.

- Preserve decorative empty-string inputs when they are present in the SET export. They must not be discarded as extra headings.
- Handle blank presentation-only rows with supporting layout evidence, even when there is no corresponding SET comment.
- Require a unique ordered match with current SET values. Ambiguous layouts remain unlabelled instead of receiving guessed names.
- Failed alignment diagnostics now include both MT5 row count and exported SET input count. The updated portal displays the capture reason after Read from MT5 and distinguishes it from unavailable screenshots.

Update through Settings → Application updates → Check for updates → Update now. Reload the portal, reconnect your VPS and choose Read from MT5 again. Missing screenshots alone do not prevent text/input-name capture. If names remain unavailable, report the new diagnostic including its row counts. The updater preserves the data profile and SET paths, keeps MT5 running and restarts AlgoDock.

Validation: 289 Windows Python tests, 5 additional native tests on a non-input desktop, 92 portal tests, MCP integration, UI scaling, packaged application startup and installer/install/update/restart/data-preserving-uninstall checks passed. The native table fixture includes a real exported empty separator and passes with and without an active input desktop. The exact user EA layout has not been inspected; verify the affected EA with a fresh read after updating.

Tested upstream commit: 3772d3a584c28cb267e1c4c06aed665001a9ca44. Upstream workflow run: 52757444820. Merged upstream commit: faf604f65ec12ff67c432b355b7098cf60973249.
