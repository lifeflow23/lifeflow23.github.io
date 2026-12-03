# LifeFlow AI

Mobile-first Arabic personal organizer: https://lifeflow23.github.io/

GitHub Pages: main branch, root folder. Default build base is /.
Editable source: lifeflow-source.zip. Run pnpm install --frozen-lockfile then pnpm build.

Records stay in this browser's IndexedDB. No desktop or local network required. Cross-device sync is not enabled. Export backups from Settings. Data from the previous origin must be exported there and imported at the new URL; it does not migrate automatically.

Smart Capture can use Gemini 3.5 Flash-Lite through a password-protected Cloudflare Worker. Sign in from Settings to enable it. Financial, unknown, and mixed sensitive input remains local. The Worker key and login password are managed secrets and are never included in this repository, website bundle, or source archive. Gemini does not send email or write records directly; the app validates proposals and saves them locally.

272 baseline checks and 62 AI checks passed. Live Gemini interpretation and isolated IndexedDB persistence were verified on November 1, 2026. Physical iPhone installation, keyboard, popup sign-in, and offline checks remain pending.

No user records or credentials are included. See ASSET-LICENSES.md.


## December 3, 2026 — batch capture

Mixed or large batches stay local. Smart Capture reports what completed and what needs review. The existing Gemini sign-in address is prefilled on this origin. 273 baseline and 65 mocked AI checks passed, plus browser batch persistence. Live Gemini on a physical iPhone has not yet been verified.

### Connection diagnostics and local draft recovery
Gemini Settings includes a one-sample connection check that saves no record. All local batch text is staged before processing so unfinished entries remain reviewable. The approval boundary for mixed and sensitive text is unchanged. Verified in 273 baseline checks, 67 AI checks and a mobile-sized browser run with a simulated Gemini service. Live sign-in and a physical iPhone still require verification.

## 1.0.0-core.1

The hosted interface now serves the verified local core: task workflows, recurrence occurrences, backup and recovery, and offline shell. Apple Calendar and Outlook sync and background OS notifications are not included. Gemini live connection has not been verified; the Worker is not deployed as part of this frontend release. The existing lifeflow-source.zip remains a historical snapshot for the preceding build. See release.json for the deployed scope.
