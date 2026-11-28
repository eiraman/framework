<!--
SPDX-FileCopyrightText: 2026 Paolo Ungari and the Eiraman contributors
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# Changelog

All notable changes to the Eiraman Extended Framework are documented in this file. The format is based on
[Keep a Changelog 1.1](https://keepachangelog.com/en/1.1.0/), and versions follow the rules for normative
texts in [community/VERSIONING.md](https://github.com/eiraman/community/blob/main/VERSIONING.md). Each
release states the version of the Eiraman Guide it is written against.

## [Unreleased]

## [0.4.0] - 2026-11-28

Written against: The Eiraman Guide 1.0.0-rc.7 (RFC 0007 and RFC 0008), for the whole release. Local candidate,
not released.
Scope: Change Requests CR-033 (decisions D11-D23, principles PR-11 and PR-12) and CR-041 (work package WP-41B:
alignment to the final text of the Guide rc.7; decisions D-041-H and D-041-I). Version bump: MINOR, new Guidance
values and a new arm of the bench are added; one suggested value is replaced (VERSIONING §2.1). The pages stay
Guidance: they add no obligation.

Depends on: The Eiraman Guide 1.0.0-rc.7 and role-profiles 0.12.0 (candidate `0a6d51b`; map
`_seniority/seniority.json` 0.5.2, local engines `motori-locali.json` 0.2.0, dialect `wire.json` 0.5.2), which
carry the same values in the field `valori_indicativi`. Status: not measured (Guide §15).

### Added

- `guidance/VALUES.md`: new values for the rules of RFC 0007.
  - Cap on model promotions: 5% of the runs per cycle (§7.1).
  - Threshold of the cost of errors in tokens: 50% over at least 3 runs of the same type of task (§7.1).
  - Review by samples with switching rules: normal 10%; tightened 100% after 2 rejected samples out of 5;
    back to normal after 5 accepted; reduced 2% with stable quality; risk class always 100% on a different
    model; review work units at most 10% of execution work units; ISO 2859-1 thresholds to be verified on the
    edition in force (§6).
  - Rate of the machine hour of the local engine, set in the mandate, no suggested value.
  - Eiraman Wire 0.2 caps: 800 characters per field, 4,000 per message, with a pointer to the registry (§12).
  - Agent context: short contexts and hand-over by reference, with the data of the feasibility test of 27
    November 2026 (tokens re-read about 95%; words in excess 31%).
  - A note that time is no longer an indicator for Digital Seniority (PR-11); E5 stays for the commitments
    made to people.
- `guidance/VALUES.md`, "Promotion": the order of promotion (input and environment, refusal, depth, repeats
  with an oracle up to the economic break-even, capability confirmed by two failures of different kinds, risk
  class at once).
- `guidance/VALUES.md`, "Not carried": two items (the SD3 fallback of decision D4, and the two failed attempts).
- `guidance/VALUES.md`, "Open points": qualification of Wire, ISO 2859-1 thresholds, User Persona tasks T01-T03
  on the local engine.
- `guidance/BENCH.md`: arm **D** in "Configurations compared"; indicators C5 (tokens re-read per accepted
  increment), C6 (cost of review), L1 (share of work by level), L2 (model promotion rate and causes), L3
  (sampling outcomes and switching) and X1 (external failure, the guide indicator of D); hypothesis H8 (R3 of
  D lower than that of A by at least 50% with no increase of external failure, to be recorded before the
  campaign); new section "Qualification of Eiraman Wire"; in "Status of the bench", the feasibility test of 27
  November 2026 with its limit (3 samples, 24 questions, 4 pilots; not a measure of the bench); two open points.

- `guidance/VALUES.md`, new values left to Guidance by RFC 0007 or RFC 0008 or carried by the registry candidate,
  each with its source: Wire cap of 2,400 characters for the field `IN` (`wire.json` 0.5.2); context threshold of
  the AI Coordinator, 150,000 tokens (`passo.py` 0.8.4); questions to the Human Manager, no value for the round
  and 5 per message by default (`passo.py` 0.8.4); a note that the values are context for the AI Manager and not
  limits on it (D-041-H); open point on values with no suggestion.
- `guidance/BENCH.md`: new section "Informal pilots of the candidate kit, 27 and 28 November 2026", with the
  facts recorded for pilots 3 to 8 and A2 (informal runs on candidates of the kit, not a campaign), the K1 judge
  results of pilots 4, 7 and 8, and the single comparison of pilot 7 (about 33 USD, score 5.7) with the baseline
  pair (about 1.6 USD, score 6.2), declared as one run and contrary evidence (source: registry 0.12.0
  changelog, "What is not measured"; RFC 0008, Acceptance evidence). Status of the bench "not measured" for rc.7;
  two open points (model of the AI Manager in the campaign; the comparison is a single run).

### Changed

- `guidance/VALUES.md`, "Promotion" and "Cost of errors": the choices that RFC 0008 gives to the AI Manager
  (promotion for depth and capability, raising the level of a role) are no longer written as choices of the AI
  Coordinator; the cap and the threshold are context of the first law, not limits on the AI Manager (D-041-H).
- `guidance/VALUES.md` and `guidance/BENCH.md`: references to the principles PR-11 and PR-12 of the project of
  the method are replaced by the Guide sections (§2 "Four differences between people and machines", §7), because
  the Guide does not cite them; every Guide section and label cited in the two pages was checked against the
  text of rc.7 and exists.
- `guidance/BENCH.md`, arm D: the configuration is now that of Guide rc.7 (RFC 0007 and RFC 0008, with the AI Manager
  as the only channel to the Human Manager); in 0.3.0 the page had no arm D. Arm A of H8 stays rc.6 with registry 0.11.1.
- `guidance/VALUES.md`, "Local engine": two dense engines are listed in the registry only as test arms of the
  bench, at SD2.
- `guidance/VALUES.md`: "Written against" moves to The Eiraman Guide 1.0.0-rc.7 (RFC 0007 and RFC 0008). Version 0.4.0.
- `guidance/VALUES.md`, fallback row: the suggested value is now "the level of the role" (Guide §7.1), not SD3
  with the SD4 exception. Decision D4 is replaced by CR-033.
- `guidance/VALUES.md`, "Local engine": by D16 the qualified local engine is a configuration of SD1 (SD2 only
  after the bench), qualified by class of task; the engines and the declaration are those of
  `motori-locali.json` 0.2.0 (it was Gemma 4 dense, 0.1.0). The maximum inputs are unchanged.
- `guidance/VALUES.md`, "Open points": the points on the qualification thresholds are merged with the new
  ones; the share of tasks outside the catalogue is joined by the cost of errors and the promotion rate as
  evidence for revising the values.
- `guidance/BENCH.md`: "Written against" moves to The Eiraman Guide 1.0.0-rc.7 (RFC 0007 and RFC 0008). Version 0.4.0.
- `guidance/BENCH.md`, "The baseline today": "high tier" and "middle tier" become "most capable model" and
  "middle model", because the role tiers of §7 are now a pyramid.
- `guidance/BENCH.md`, "Open points": the baseline tiers become baseline models; the note that D is not yet
  recorded is added.
- `README.md`: version of the pages and the description of the `seniority/` and `guidance/` rows.

### Removed

- `guidance/VALUES.md`: the suggested fallback value SD3 with the SD4 exception (decision D4).
- `guidance/VALUES.md`: "Attempts before promotion" (two failed attempts), replaced by "Promotion".
- `guidance/VALUES.md`: the reference to the fields `fallback`, `fallback_indicativo` and
  `fallback_eccezione` of the Digital Seniority map.
- `guidance/VALUES.md`: the single local engine Gemma 4 dense, replaced by the declaration of
  `motori-locali.json` 0.2.0, and the open point on the tested value of the maximum input in its old form.
- `guidance/BENCH.md`: the "Baseline tiers" wording of the open point.

## [0.3.0] - 2026-11-27

Written against: Eiraman Guide 1.0.0-rc.6 (candidate), for the whole release.
Scope: Change Requests CR-030 of the method project, work package WP-30D, and CR-031 (decision D-031-B, the
Guidance on the test bench). Version bump: MINOR, new Guidance values and a new section are added
(VERSIONING §2.1). The page stays Guidance: it adds no obligation. The candidate 0.3.0 is not tagged or
released, so the new page is added to it and the version stays 0.3.0: it is the same MINOR step from 0.2.1.

### Added

- `guidance/VALUES.md`, "Indicative values of specification 0.3": the values that specification 0.3
  (historical) gave as "Indicazione" or as figures, each under its own heading with the rule of the Guide
  that governs it and its source in specification 0.3: deadlines of a Do (3 + 3 working days, 4 hours for an
  urgent Do), Wave spending thresholds (80% and 100%), weekly cycle, reference of 3 ordinary Do per cycle,
  about 30 minutes of the Human Manager's attention, number of candidates (K3), calibration sample of E6
  (about 20 decisions), two attempts before promotion, calibration set of the comprehension test (about 5
  documents). Two items are listed as not carried (the fixed SD4 fallback, superseded by D4; the different
  model for security and personal data, now a rule of the Guide, §6).
- `guidance/VALUES.md`, "Local engine": the local engine of the registry (Gemma 4, status to be qualified)
  and the maximum input of each task it is given, as declared in the registry (`motori-locali.json` 0.1.0).
  No qualification threshold is suggested.
- `README.md`: the local engine is named in the `seniority/` row.
- `guidance/BENCH.md`, new page, written against Eiraman Guide 1.0.0-rc.6 and status draft: the
  Guidance that §15, "Measuring the method", assigns to the Extended Framework (decision D-031-B, CR-031).
  It carries the baseline of today (Opus as high tier, Sonnet as middle tier, fixed instructions, rerun at
  every change of model), the configurations compared (CB, CE, CE−x, CE′, CB×n), the seven pilots A1-A7 with
  their state at 27 November 2026, the three cycles, the roles (simulated Human Manager with its public
  parameters, literal testers, launcher), the indicators and the measure of the cost of realignment (two
  doors), what counts as the same result, repetitions (5) and confidence intervals, the hypotheses H1-H7 of
  the first campaign as an example, limits, isolation and contamination rules, the run record, the
  consequences and the status ("not measured": no campaign completed). It records nine open points, each with its own title. Reserved
  content of the bench (scenarios, expectations, answers of the simulated Human Manager) is not carried.
- `README.md` and `guidance/VALUES.md`: link to `guidance/BENCH.md`.

### Changed

- `guidance/VALUES.md`: "Written against" moves from Guide 1.0.0-rc.3 to 1.0.0-rc.6. Every section the page
  cites (§0 Values and Guidance, §5 E6 and Silence never approves a Do, §6 K3, K6 and Security and personal
  data, §7 Hard blinding, §7.1 Fallback and Promotion and reduction, §8 Wave, Governance cycle, Escalation
  load and Declared and observed values, §9, §12 Comprehension test, §14 Local engines in the informative
  mode, §14.1 level 1 evidence) was checked against the text of rc.6 and exists with the same number and
  label; the text of E6, K6, Fallback and Promotion and reduction is unchanged since rc.3.
- `guidance/VALUES.md`: the paragraph on the fallback no longer names versions of the registry and of the
  tools; it says that the fixed SD4 of the early registry releases is superseded.

## [0.2.1] - 2026-11-26

Written against: Eiraman Guide 1.0.0-rc.3.
Scope: Change Request CR-010 of the method project. Corrections from the independent re-review of 0.2.0
(REV-CONS-C). Version bump: PATCH, wording only.

### Fixed

- `guidance/VALUES.md`: the two rows on E6 name the rule "E6 · Measurement" and the decisions that are
  counted (reserved decisions for under-escalation, Do escalations for over-escalation); the example on the
  time needed counts reserved decisions examined per cycle, which is the denominator of under-escalation (it
  said Do escalations).

## [0.2.0] - 2026-11-26

Written against: Eiraman Guide 1.0.0-rc.3.
Scope: Change Request CR-010 of the method project (Wave CONS-01), which carries out the Extended Framework
part of CR-009 (RFC 0003, "Impact"). Version bump: MINOR, a new page is added (VERSIONING §2.1). The page
is Guidance: it adds no obligation.

Depends on: tools 0.3.0 and role-profiles 0.6.0 (Digital Seniority map 0.2.0), which carry the same fallback
value and exception. Order of publication: tools, then role-profiles, then this release. RFC 0003 expected
this release to give Guidance values for the fallback level, the minimum number of packages of K6 and the
sample of E6: the first two are given; the sample of E6 is deferred, because no value has been decided.

### Added

- `guidance/VALUES.md`, draft: the values suggested where the Guide leaves a number to the mandate.
  - Fallback level for tasks outside the catalogue (Guide §7.1): SD3, with the exception of tasks that by
    their nature belong to the Lead level, which start at SD4 (decision D4 of the Human Manager, 26 November
    2026; RFC 0003, item 10).
  - K6 (Guide §6): a type of package is one task of the catalogue of a Role Profile; at least 10 packages
    (correction R14, approved on 26 November 2026; RFC 0003, item 7).
  - No value is suggested for the minimum margin of K6 or for the sample and confidence level of E6: both
    are listed as open points. For E6 the page gives the arithmetic of the sample size under stated
    assumptions (95% confidence, one-sided bound and two-sided interval, no error observed), marked as
    arithmetic and not as a suggested value.

### Changed

- `README.md`: the status says that the first page exists, and the table lists the folder `guidance/`.

## [0.1.2] - 2026-11-26

Scope: Change Requests CR-005 and CR-006 of the method project. Version bump: PATCH, workflow only;
no text of the Extended Framework changes.

### Fixed

- CI, `compliance.yml`: the local-path check removes http(s) URLs from the matched lines and matches
  again, so a path segment inside a URL (such as `/home/` in an official ISO URL) is no longer flagged.
  The block is the one of `role-profiles` v0.4.1 (only that step is replaced; the rest of this repository's workflow is unchanged). Change Requests CR-005 and CR-006 of the
  method project.

## [0.1.1] - 2026-11-26

Written against: Eiraman Guide 1.0.0-rc.1.

### Added

- This changelog, and the CI workflow `changelog.yml`.

## [0.1.0] - 2026-11-25

First public release, published as commit `c2eb43c` of `github.com/eiraman/framework` during the
restricted launch of 25 November 2026. It was not tagged; the version number was assigned afterwards.
The tag `v0.1.0` will be applied retroactively to that commit.
Written against: Eiraman Guide 1.0.0-rc.1 (published as "1.0-rc").

### Added

- Skeleton only, with no content yet: `README.md` lists the planned folders (`levels/`, `templates/`,
  `gate/`, `seniority/`) and their owning working groups, from the split of the specification 0.3 into
  Guide, Extended Framework, Tools and Cases.
- Licence CC BY-SA 4.0 for texts derived from the Guide; CI compliance checks and Markdown link check.

[Unreleased]: https://github.com/eiraman/framework/compare/v0.3.0...main
[0.3.0]: https://github.com/eiraman/framework/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/eiraman/framework/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/eiraman/framework/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/eiraman/framework/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/eiraman/framework/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/eiraman/framework/releases/tag/v0.1.0
