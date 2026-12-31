<!-- markdownlint-disable MD033 MD012 -->

# Lab Assistant's Toolkit — prepare, print, and operate approved ZQM Labs events

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Labs — Z's Quests & Mischief</strong><br>
  <a href="https://zqmlabs.com">zqmlabs.com</a> •
  <a href="https://github.com/ZQM-Labs">GitHub</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

The **ZQM Labs scavenger-hunt organizer toolkit** helps a host prepare and run a location-based game in a school, workplace, neighborhood, or community venue. It covers setup checklists, QR-sign generation and printing, event-day troubleshooting, and FAQs. Organizers should verify venue permissions, supervision, weather plans, accessibility, and the specific kit's requirements before an event.

## Purpose and scope

Host-facing guides and offline tools for preparing QR kits, print materials, and community events. Generated artifacts do not activate a game or certify venue readiness.

## Status

**Status:** Active, public. Organizer ("Lab Assistant") operations documentation for ZQM Labs games.

**What this repository is:** The day-of operations kit for organizers: the setup checklist, QR sign generation guidance, print specs, day-of troubleshooting guide, and FAQ (`guides/`, `faq.md`).

**What it contributes:** It is the operational half of running an event — everything an organizer needs between receiving a kit and event night. Game content itself lives in quest-packs; field failures and adaptations found using this toolkit are recorded in playtests.

## Quickstart

1. [`guides/setup-checklist.md`](guides/setup-checklist.md) — the
   week-by-week countdown: what to do 2 weeks out, 1 week out, the day
   before, and day-of.
2. [`guides/qr-generator.md`](guides/qr-generator.md) — generate, test,
   and print QR signs for your kit (uses the in-repo
   [`qr-kit/`](qr-kit/) generator).
3. [`guides/print-specs.md`](guides/print-specs.md) — how to print the
   QR signs so they scan in sunlight, rain, and low light.
4. [`guides/day-of-troubleshooting.md`](guides/day-of-troubleshooting.md)
   — QR won't scan, GPS drift, ties, rain plan. Read once before the
   event; keep on your phone during it.
5. [`faq.md`](faq.md) — the questions organizers actually ask.

### Usage

Work through the setup checklist before your event, print your materials
using the print specs, and keep the day-of troubleshooting guide handy
while the game runs. Start with [Start here](docs/index.md) if this is your
first event.
undefined

### Installation

No build step: the toolkit is Markdown guides, templates, and small Python
scripts. Clone the repo and work from its root. The documentation checks need
Python 3; QR sign generation additionally requires the `segno` dependency:

```bash
git clone https://github.com/ZQM-Labs/organizer-toolkit.git
cd organizer-toolkit
python -m pip install -r qr-kit/requirements.txt
```

The dependency above is needed for QR sign generation; the offline Python
preflight itself uses the standard library. To run the documentation checks locally (Python 3, no extra dependencies):

```bash
python scripts/check_docs.py
```

## Print safety: validate the six-stop QR kit against the actual quest pack

Run the new [offline kit and quest-pack preflight](qr-kit/README.md) before distributing printed signs:

```bash
python3 qr-kit/preflight.py qr-kit/kit-config.example.json
python3 qr-kit/preflight.py path/to/private-kit.json --pack path/to/private-pack.json
python3 qr-kit/generate_qr_signs.py path/to/private-kit.json out/private-signs.html --pack path/to/private-pack.json
```

The **public example is structurally valid but not a verified or booked event**. The preflight checks six unique stop orders and codes, safe HTTPS player URL construction, and optional exact pack ID/name/code alignment. It never verifies host entitlements, venue approvals, browser compatibility or field safety. Without `--pack`, generated signs carry an explicit unverified warning. Never commit printed sign HTML, active access codes, participant locations or paid answers to a public repository.

## Offline host-run event kit generator

The [host-owned Community Day generator](event-kit/README.md) creates an **offline printable event sheet and JSON schedule** from a strict, timezone-aware template. It supports anonymous staggered starts, an optional cooperative finale, six consent-safe observation cards, and a deterministic optional reflection prompt. Four planning-only community, heritage, team and seasonal examples are included. It **does not** create a playable quest, schedule server-side unlocks, track players, take photos, expose live GPS, or deploy new services. Use the existing private QR-kit workflow for actual approved editions.

## Privacy-safe host outcome reporting (offline)

The [aggregate outcomes calculator](event-kit/OUTCOMES.md) produces locally computed, small-cohort-suppressed completion, optional-sharing, duration and prospective host-sales funnel summaries from **manually entered team counts**. It does not collect player locations, link to payment systems, or produce verified commercial results. A synthetic example and regression tests are included; no measured ZQM conversion rates are claimed.

## New pilot formats (planning only)

The [civic and tourism six-stop pilot packet](guides/civic-tourism-pilot.md) provides a scoped host intake, an editorial canvas and pre-release venue, licensing and accessibility checks. It does **not** represent a ready-made city route or guaranteed white-label service.

The [safe team challenges guide](guides/asynchronous-team-challenges.md) provides cooperative and staggered-start play options using existing route concepts, without asserting deployed real-time multiplayer or live GPS tracking.

## The 60-second version

For an **approved and tested** event, a host uses six QR stop signs, a start
poster, a matching six-stop quest pack, and a supported browser-player link.
The host validates the content and sign codes, secures venue and sign permissions,
tests QR/manual/GPS fallback on real devices, and confirms the exact
edition/entitlement before inviting participants. A generated HTML sheet or
static event plan is **not** an activated or independently verified hosted game.

## Quest packs

Game content lives in
[ZQM-Labs/quest-packs](https://github.com/ZQM-Labs/quest-packs) —
including a **free editable six-stop JSON sample** for learning and authorized local adaptation. It is distinct from the built-in browser demo and does not designate a permitted public route.

## Community-first hosting

ZQM Labs is designed around communities using shared stories to bring people
together. The current operational kit is still a location-based event format;
adapt each run to the venue, audience, access needs, and support capacity
rather than assuming every location or format is already supported.

Before hosting:

1. **Choose a safe, accessible route.** Confirm permission for every stop,
   avoid traffic hazards and inaccessible paths, and offer a non-GPS
   alternative where practical.
2. **Adapt the experience to the group.** Consider age range, language,
   cultural context, sensory needs, weather, and whether the event should be
   spooky or family-friendly.
3. **Keep participation voluntary.** Explain what location permissions the
   game uses, do not collect unnecessary personal information, and provide a
   clear way to participate without sharing a public team name.
4. **Capture feedback responsibly.** Ask participants before taking or
   publishing photos. Send playtest observations without names or identifying
   details unless participants have explicitly agreed.
5. **Report what changed.** Note venue-specific adaptations, accessibility
   barriers, technical failures, and suggestions for the next community.

The toolkit supports local hosts today. Worldwide event fulfillment,
translation coverage, and a global organizer network should not be assumed
unless separately confirmed.

Questions? <zqmcomputing@gmail.com> · <https://zqmlabs.com>

*Play more. Plan less.*

<!-- ZQM-FOOTER-START -->
<!-- markdownlint-disable MD033 -->
---

<p align="center">
  <em>Play more. Plan less.</em><br>
  <a href="https://zqmlabs.com">zqmlabs.com</a> •
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a> •
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-FOOTER-END -->

## Field-readiness gate

The checklist and print instructions are operational guidance; they do not prove that a particular route or kit has been physically validated. Before an event, record the specific edition and player version, then verify:

- Permission and safe placement for every sign; no placement requiring entry onto private property or unsafe crossing.
- QR readability from realistic approach distance, at actual print size, in expected lighting and weather.
- GPS behavior on the intended devices and route, including drift and no-fix conditions.
- The manual/observation fallback for people without GPS, location permission, or a working camera.
- A practical accessible alternative for each checkpoint and a clear stop/withdrawal option.
- Battery/network failure, offline resume, and who to contact if the game cannot continue.
- Content, answer key, route map, and print set all match the same released edition.

Record failures and adaptations in the [playtest repository](https://github.com/ZQM-Labs/playtests). Never describe a route as safe or accessible solely because the digital player works in a browser.

## Related repos

- [quest-player](https://github.com/ZQM-Labs/quest-player) — the player PWA
- quest-analytics — team analytics + tracking backend (private repo)
- [quest-authoring](https://github.com/ZQM-Labs/quest-authoring) — quest pack spec, validator, and generator
- [quest-packs](https://github.com/ZQM-Labs/quest-packs) — ready-to-play quest packs
- [playtests](https://github.com/ZQM-Labs/playtests) — playtest protocol and results
- [zqmlabs-site](https://github.com/ZQM-Labs/zqmlabs-site) — the public website

## Validation

This repository uses GitHub Actions for continuous integration. See [CI workflow](.github/workflows/ci.yml) for details.

To validate locally:

```bash
# Run documentation checks
python scripts/check_docs.py
```

## Coordinate reference systems and spatial semantics

This repository provides host procedures, QR/sign generation, and offline event planning; it does not certify the geographic accuracy or safety of a route. Route coordinates and checkpoint definitions belong to the exact quest pack and must be checked against the real venue. GPS is a fallible arrival method; test device accuracy and provide approved manual alternatives. Do not treat generated QR signs, sample coordinates, or a printable schedule as proof of venue approval or field readiness.

## Data provenance and licensing

The public example kit is structurally valid but is not a verified or booked event. The offline host-run generator and outcome calculator use local/manual inputs; they do not create playable quests, track player locations, take photos, link to payment systems, or establish measured commercial results. Keep active access codes, private kit JSON, paid answers, printed sign HTML, participant locations, and personal data out of public repositories. Record provenance/license for third-party maps, images, and printed materials.

## Performance and operational limits

The QR preflight checks structure, code uniqueness, safe HTTPS player URL construction, and optional alignment to an exact pack; it does not verify entitlements, venue approvals, browser compatibility, or field safety. The offline event-kit generator creates a printable sheet and JSON schedule only. Neither tool provisions a live event or backend service. Test print quality, QR scanning, GPS/manual fallback, and host procedures on the actual devices and venue.

## Security and privacy

Treat active QR/access codes as private bearer material. Never commit generated sign HTML, private kit files, participant locations, or paid answers. The aggregate outcomes calculator accepts manually entered team counts and suppresses small cohorts; do not infer individual outcomes or measured sales conversions from synthetic examples. Restrict access to private kit files and use approved channels for organizer delivery. Venue permissions, supervision, weather, accessibility, and emergency plans remain human operational gates.

## Relationships

- **Quest content:** [quest-packs](https://github.com/ZQM-Labs/quest-packs) stores public samples and release editions; [quest-authoring](https://github.com/ZQM-Labs/quest-authoring) defines the format and validator.
- **Player runtime:** [quest-player](https://github.com/ZQM-Labs/quest-player) consumes packs and supports QR, typed-code, GPS, and observation fallback paths where configured.
- **Field evidence:** [playtests](https://github.com/ZQM-Labs/playtests) records version-specific device and venue outcomes; a generated kit is not a playtest.

## Maintenance

Maintained independently by ZQM Labs. Documentation checks use Python; QR generation requires the `segno` dependency from `qr-kit/requirements.txt`. The CI workflow also runs local QR-manager checks and Python/Node tests on the self-hosted runners. Revalidate generated QR output, pack alignment, privacy suppression, and print behavior whenever kit formats or player URLs change.

## License

MIT — see [LICENSE](LICENSE).


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. If required context is unavailable, affected work is blocked. The private institutional source is intentionally not linked from this public repository. Preserve the published contribution guidance; material changes use branches and pull requests. This notice does not authorize merges or deployments.
