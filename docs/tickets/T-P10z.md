# T-P10z: Invite PNG users to visit thohared.dev

Author/implementer: Codex (GPT-6). Owner requested this change on 2026-12-16.
Research: T-P10z-research F1–F5. Contract: P-29, §2.2–2.3, §4.6/4.9,
P-14(5), P-20. Standing owner instruction authorizes merge after checks/review.

Write set: src/ui/panel.ts, src/ui/panel.css and this ticket. Research and
the P-29 spec amendment precede implementation in separate commits.

Display “Visit thohared.dev ↗” as a secondary link in successful PNG feedback.
Keep it after Download PNG, hide it for unavailable results/recovery, open
only on user activation in a new tab with noopener/noreferrer. Native keyboard
access and a 44px minimum touch target. Preserve the primary download action.

Validation: npm run ci, npm run build, existing cloud CI/PG/PNG workflows,
preview export/download/link inspection and independent review. No new test
mirroring the markup; reuse existing export and no-network coverage. No
fixture changes, dependencies or edits to the renderer/download controller.
No claims of physical-device performance or Safari certification.

TODO(spec): F4 resolved by the preceding standalone P-29 amendment.
