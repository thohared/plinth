# T-P10z research: portfolio link after PNG export

Author: Codex (GPT-6), 2026-12-16. Read-only baseline:
`f980ced07ea4cddd51f8aa30338ada788af49645`, fetched from origin/main.
Owner requests an invitation to visit thohared.dev when exporting an image.

1. Clauses: §2.2–2.3 (network/image privacy), §4.6 (PNG), §4.9 and
   P-14(5) (English, accessible mobile/desktop feedback), P-20 (no custom events).
2. Existing surfaces: src/ui/panel.ts:createPanel, lines 227–261, creates PNG
   feedback and subscribes to DownloadState; src/export/download.ts:createDownload
   provides success/error/busy state and owns blob URLs. src/ui/panel.css
   styles the scrollable status within fixed export feedback.
3. Findings:
   - F1: The success/download UI exists; no portfolio invitation exists.
   - F2: A fixed external anchor can be displayed only while a successful
     result is available, inside the existing scrollable status. Rebuilding
     the status currently replaces its children, including on download clicks.
   - F3: No PNG renderer/export change is necessary. No watermark, image upload,
     automatic navigation, tracking event, new dependency or persistent state.
   - F4: The spec does not yet describe the requested voluntary outbound link.
     Record the owner's request as standalone P-29 before implementation.
   - F5: Existing PNG/browser/no-network checks cover export success, errors,
     recovery, downloads and mobile. Reuse them and inspect the link's visibility,
     new-tab attributes, keyboard access and download behavior on preview.

No rendering technique is changed; no Three.js technique-vault entry applies.
