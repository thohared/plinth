# Favicon fallbacks for search results

Thohared requested PNG and ICO fallbacks after Brave Search displayed its globe
instead of the Plinth icon. The cause on Brave's side is not verified. These
files offer additional formats, not a guarantee about result presentation.

Scope: the homepage `rel="icon"` declarations and two same-origin assets made
from the existing `public/favicon.svg`. Preserve the SVG and the social card.
This is a static follow-up to T-P10a under §8/T-P10, not a change to app rendering
or a new runtime service (§2.2–2.3). No spec or baseline edits.

Acceptance: decode a 48×48 PNG and a 16/32/48 px ICO, verify both are included
unchanged in the Vite build and linked from its homepage, and run existing CI.
After fresh-context review and owner merge, verify both public production URLs;
Brave visibility can only be confirmed separately in actual search results.
