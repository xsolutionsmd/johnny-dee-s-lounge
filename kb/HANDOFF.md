# Handoff

## Current R8 result — October 18, 2026

Workflow: server-first (default). PR7 released the expanded menu at production
revision `c4c0fa83f991d2a85584ec6b8f5e0cd2264c1e25`. Production and both personal
previews independently report that revision at their uncached `/version.json`.
The application tree is `d9defca42fe8e69aa47d71e576887c592cdcf7e4`, identical to
`edf6cedac2a6531eb48081c3f37bf08811a590f0`, the accepted R8 live preview review.

- [Production](https://johnny-dee-s-lounge.xsolutionsmd.com/) and [Menu](https://johnny-dee-s-lounge.xsolutionsmd.com/menu/)
- [Derek preview](https://johnny-dee-s-lounge-derek-dev.xsolutionsmd.com/) — `derek-dev`
- [Abdul preview](https://johnny-dee-s-lounge-abdul-dev.xsolutionsmd.com/) — `abdul-dev`
- [Repository](https://github.com/xsolutionsmd/johnny-dee-s-lounge) and [Actions](https://github.com/xsolutionsmd/johnny-dee-s-lounge/actions)
- [R8 application PR7](https://github.com/xsolutionsmd/johnny-dee-s-lounge/pull/7)

The 38 sourced menu selections now have 29 distinct photographs directly beside
their matching dishes. Ten accurate mappings were added in R8 and the incorrect
Lounge Club/Italian-sub duplication was removed. The Lounge Club remains text-only.
All six filter states return 38/7/6/4/12/9 items. Home, Menu, Catering and Visit
remain four native documents. Joe Allen-derived layout, Instrument Sans, authentic
logo, existing gallery, navigation, motion and phone/directions links are preserved.

## Independent production verification

GPT-6.1-Sol High, Standard independently inspected actual production after PR7,
reusing the accepted full R8 preview review. All 29 production photo compositions
were viewed on desktop; the ten new mappings and crops were checked at 375px.
All four pages were checked at 1440×900, 375×812 and 320×812, with loaded images,
zero horizontal overflow and contained controls. Filters, native navigation,
back/forward, actual browser reloads, drawer initial focus/Tab wrapping/Escape/
explicit Close/outside dismissal and gallery open/next/Escape/focus restoration
passed. Trusted phone, Maps and Facebook clicks were intercepted before dispatch;
no call, order or customer message was sent. No actionable defect was found in
this bounded pass. Astra owns implementation; the no-Claude correction remains.

All six source release/CI runs passed for `c4c0fa8`: main release
[39098874529](https://github.com/xsolutionsmd/johnny-dee-s-lounge/actions/runs/39098874529),
Derek preview [39098883602](https://github.com/xsolutionsmd/johnny-dee-s-lounge/actions/runs/39098883602),
Abdul preview [39098883623](https://github.com/xsolutionsmd/johnny-dee-s-lounge/actions/runs/39098883623),
and CI runs 39098874527/39098883588/39098883599.
Health, exact source versions, HTTPS/noindex and all 12 page/environment direct-load
and uncached refresh combinations passed. Subsequent documentation-only revisions
must preserve the app tree above; use each environment's version endpoint and its
matching branch Actions run for the exact deployed documentation revision.

Astra's scoped release receipt records 24 healthy containers, including 21 sibling
services, with gateway unchanged. Independent Charcoal preview changes are separate.
This final Sol pass made no app or server changes. No infrastructure rebuild or
extra local app suite was needed for the identical app tree. Physical touch,
other engines and forced reduced-motion runtime remain untested.

## Honest coverage and owner inputs

The request for a photo of every menu item remains partially unmet: **29/38**,
with nine exact gaps: The Lounge Club; French dip; Chef's catch of the day; New York
strip steak; Baked rigatoni with meat sauce; Maryland crab soup; Turkey noodle;
Homemade chili; Greek salad. Do not substitute the turkey-club or
rigatoni-and-sausage variants. Of the 29 mappings, 27 have caption/source support;
Reuben platter and fried calamari retain inferred identity caveats.

Soup du jour identifies a past split-pea preparation, and fried oysters identifies
the pictured sandwich preparation. Historical/customer photos have mixed quality
and sometimes home plating. No current menu availability or prices are promised.
Current owner-issued full menu/prices, confirmed daily hours and catering
terms/capacity remain needed. No ordering, reservation, form or staff-delivery
backend is represented as connected.

Owner permission is confirmed for all gathered business assets across every source
and environment. Never ask again per asset or source; preserve provenance and
accurate captions. Research is complete to the recorded accessible source limits,
not an exhaustive historical-account claim. See [media](media.md) and [sources](sources.md).

## Delivery and continuation

The expanded private archive contains 48 canonical originals: the existing 12 plus
36 new originals, not 48 different menu items. Its 54 entries include source manifest,
coverage, media notes and JSON/CSV/gallery reconciliation for all 38 rendered items.
The current verified archive is `johnny-dee-s-lounge-assets-21643417b4.zip`
(10,109,540 bytes; SHA-256 `e6892009e06276293623bd2f82349e17ca8b8b70942b27aafb31f1578a8df8af`).
Originals and private sales/operating records remain outside this public repository.

Final delivery receipt location: the existing Johnny Dee's first-live Slack thread
in sidehustle2026, #important-files-and-updates, with persisted receipts maintained
privately. Exact final environment/Actions and delivery readbacks are recorded after
documentation promotion to avoid self-referential receipt commits. A new clone can
continue technical work from this public KB, source, source links and live versions;
private originals are for the authorized team archive.

The coordinator owns final acceptance and promotion. Keep `main`, `derek-dev` and
`abdul-dev` environment boundaries. Modern content/reconstruct/backend/refine
gates were introduced during this legacy run; no retrospective Claude/REA success
or historical ordered acceptance is fabricated. Scoped ownership and actual review/
release evidence are intentional. Do not rebuild this accepted design to silence
legacy gate status.

Parent cleanup recycled 30 verified entries totaling 33,453,191 bytes; this is
recycled size, not space freed. Vite PID22588 was stopped; node_modules/dist and
verified staging duplicates were removed. Retain canonical 48 originals, current
ZIP, source and selected review evidence. Retain 13 unselected research alternatives
for the next exact-dish/source-caveat follow-up. No local Docker was created.
Preserve all three Oracle environments, siblings and gateway.

Next action: coordinator checks final release/delivery receipts and accepts this
scoped R8 handoff; subsequent content work requires the exact missing photos or
new owner menu/hours/catering information. Detailed test scope is in
[validation](../docs/VALIDATION.md); design and functionality context are in
[template blueprint](template-blueprint.md), [design brief](design-brief.md),
[features](features.md) and [API](../docs/API.md).

## December 22, 2026 hosting

The Roost preview is https://johnnydee-sandbox.xsolutionsmd.com. The dev branch stays in Git with its separate work. The hosting change is limited to disabling its runtime in `ops.yaml`. Check both sites after release.

## December 22, 2026 runtime revision

The final image now passes its build revision to the existing entrypoint. Roost still supplies GIT_SHA first. Verify the exact commit at /version.json in the container check and again on the live site. Site content and preview settings are unchanged.
