# Initial import setup notes

## Deployment limitation

Bootstrap verification succeeds with the npm/Vite development lifecycle.

Deploy preview is intentionally skipped because this TanStack Start application
requires its generated `dist/server` bundle and the repository's `server.js`
runtime. The core `/api/chat` route also requires that server runtime. Publishing
only `dist/client` with the static adapter would disable core application
behavior.

`figma make verify-deploy` currently reports that `.figma/make/deploy` is
missing. A safe deploy script cannot be generated under the setup-only boundary:
the available automatic runtime contract is for the generated Payload/Next.js
template, not this custom TanStack Start server.

To enable Figma deployment, migrate the application to a supported runtime
contract or provide a supported deployment adapter for this server architecture.
