<!--
SPDX-FileCopyrightText: 2026 Paolo Ungari and the Eiraman contributors
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# Guidance values

Version 0.4.0. Written against: The Eiraman Guide 1.0.0-rc.7 (release candidate; RFC 0007 and RFC 0008, not
measured). Status:
**draft**, proposed by the Steward until the working groups that own these values are formed.

The Guide states no numbers: where a rule needs a value, the mandate of each project sets it. This page
gives the values the maintainers suggest as a starting point. They are **Guidance**, not obligations: a
mandate may set different values, and a project conforms to the Guide whatever value its mandate sets. Each
row names the rule of the Guide, the suggested value and the decision it comes from.

The Guidance for measuring the method on the test bench (baseline, indicators, repetitions, limits) is on its
own page, [BENCH.md](BENCH.md).

## Values

| Rule of the Guide | What the mandate sets | Suggested value | Source |
|---|---|---|---|
| §7.1, Fallback | The Digital Seniority level at which a task outside the catalogue runs | **The level of the role** that performs it (Guide §7.1). Not a value of the mandate any more | Decision D4 of the Human Manager (26 November 2026) is replaced by CR-033 (RFC 0007), 27 November 2026 |
| §6, K6, type of package | What counts as a type of package when the competitive mechanism is compared with a single executor | One task of the catalogue of a Role Profile | Correction R14, approved by the Human Manager on 26 November 2026; RFC 0003, item 7 |
| §6, K6, minimum number of packages | How many packages of a type are needed before the comparison counts | At least **10** | As above |
| §6, K6, minimum margin | The margin over a single executor below which the type returns to a single executor | No suggested value yet | — |
| §5, E6 Measurement, sample size | How many decisions the process reviewer examines: reserved decisions for under-escalation, Do escalations for over-escalation | No suggested value yet; see the note below | — |
| §5, E6 Measurement, confidence level | The confidence level of the interval the process reviewer reports | No suggested value yet; see the note below | — |
| §7.1, Promotion and reduction | The share of runs per cycle that model promotions reach; it is context of the first law of the AI Manager, not a limit on its decisions | **5%** of the runs per cycle | Decision D23 of the Scope Management register (CR-033, 27 November 2026); RFC 0007, Impact. The registry carries the same value (`valori_indicativi`) |
| §7.1, Raising the level of a role; Cost of errors | The threshold of the cost of errors in tokens above which the AI Coordinator records an open choice for the AI Manager, which may raise the level of a role by one step | **50%** of the tokens of the type of task, over at least **3 runs** of the same type of task | Decisions D17 (without the part on time) and D23 of the Scope Management register (CR-033); RFC 0007, Impact. The registry carries the same value |
| §6, Review by samples | The share of the Work Packages outside the risk class that is reviewed, and the switching rules | Normal **10%**; see [Review by samples](#review-by-samples) | Decision D22 of the Scope Management register (CR-033); RFC 0007, Impact (ISO 2859-1 plans). The registry carries the same values |
| §7, Unit Cost; §7.1, Cost per level | The rate of a machine hour of a local engine | Set in the mandate; no suggested value | Registry `valori_indicativi.ora_macchina_locale` |
| §12, Messages between agents | The caps on the length of a message in the agent dialect | **800 characters** per field (**2,400** for the field `IN`), **4,000** per message (Eiraman Wire 0.2) | Registry `_dialetto/wire.json` 0.5.2, `limiti` |
| §12, Messages between agents; §7, Agentic Scrum | The context of an agent and the hand-over between agents | Short contexts; hand-over by reference, not by copy | RFC 0007, Motivation (where tokens go) |
| RFC 0008: left to the registry and Guidance | The context of the AI Coordinator above which it asks the AI Manager to restart it | **150,000 tokens**, changed in the project by the AI Manager (`limiti.soglia_contesto`) | Registry `controllore/tools/passo.py` 0.8.4 (`SOGLIA_CONTESTO`), `controllore/CHANGELOG.md` 0.17.5 |
| §8, Question round | The number of questions of the round that reach the Human Manager | No suggested value for the round; **5 questions per message** by default in the registry tools (`limiti.domande_per_messaggio`) | Registry `controllore/tools/passo.py` 0.8.4 (`LIMITE_DOMANDE`) |

The fallback is the level of the role in the Digital Seniority map of the Role Profile registry
(`_seniority/seniority.json`; the fields `fallback_indicativo` and `fallback_eccezione` no longer apply). The
SD3 value with the SD4 exception (decision D4) and the fixed SD4 fallback of the early releases of the
registry are superseded. The Guide adds, as a rule and not as Guidance, that the AI Coordinator records every
task run outside the catalogue and reports their share in the cycle review (§7.1, "Fallback"). The values of
the rows on promotion, cost of errors, review by samples, machine hour and Wire are carried in the registry
in the field `valori_indicativi` of the same file; the Wire limits and the context threshold are also in the
files named in the Source column.

**The values are context, not limits.** The AI Manager is bound only by its four laws (Guide §2, "The laws of
the AI Manager"; RFC 0008, decision D-041-H). The cap on promotions, the threshold of the cost of errors and
the sampling rates are values of the mandate that the AI Manager takes as context of the first law; this page
does not turn them into rules for it.

Time is not an indicator for Digital Seniority any more (Guide §2, "Four differences between people and
machines", and §7): only quality and cost count in the choices of level. E5 stays for the commitments made to
people, such as release dates.

## Note on the sample for E6

The Guide requires under-escalation and over-escalation to be reported as estimates, with the number of
decisions examined and their confidence interval, and counts a threshold as met only if the unfavourable
bound of the interval stays within it (§5, E6). It does not set the confidence level, and no value has been
decided for it.

The figures below are arithmetic, not a suggested value. They assume that no error is found in the sample
and that the decisions examined are independent. The number of decisions depends on how the interval is
built, which the Guide does not say either:

| Threshold to demonstrate | One-sided bound at 95% | Two-sided interval at 95% |
|---|---|---|
| Below 10% | 29 decisions (about 30) | 36 decisions (about 37) |
| Below 5% | 59 decisions (about 60) | 72 decisions (about 74) |

The exact numbers come from the binomial distribution; the rounded ones from the approximations 3/n and
3.7/n. With errors in the sample, or at a higher confidence level, more decisions are needed. As an example,
a project in which three reserved decisions per governance cycle are examined would need
about ten cycles to show a rate below 10% with the one-sided bound: the evidence for level 1 (Guide §14.1)
takes that long to collect.

## Indicative values of specification 0.3

Specification 0.3, now historical, marked some values as "Indicazione" (a recommended value that the
mandate may change) and gave other figures without the mark. The Guide keeps the mechanism and leaves the
value to the mandate (§0, "Values and Guidance"); the values are carried here as Guidance, with the section
of the Guide that governs the mechanism and the section of specification 0.3 they come from. Each value has
its own heading, so that other pages can link to it. A mandate may set a different value.

### Deadlines of a Do

- **Ordinary Do:** 3 working days for the Human Manager to answer, then a reminder, then another 3 working
  days.
- **Urgent Do:** 4 hours.

Mechanism: Guide §5, "Silence never approves a Do" (reminder at the deadline, the package leaves the Wave
when the reminder's deadline also passes) and "Urgent containment" (the mandate sets the deadlines).
Source: specification 0.3 §3, marked "Indicazione".

### Wave spending thresholds

- **Early warning:** at **80%** of the Wave spending cap the AI Coordinator flags the Wave.
- **Deny on new work:** at **100%** of the cap the environment denies new work and the Wave closes with a
  checkpoint.

Mechanism: Guide §8, "Wave" (the mandate sets both thresholds; the cap and the maximum duration apply
whichever is reached first). Source: specification 0.3 §5, not marked "Indicazione" but stated as a figure.

### Cadence of the governance cycle

**Weekly.** Mechanism: Guide §8, "Governance cycle" and "Declared and observed values" (the mandate sets
cadence and reference values; a declared value changes only at a cycle review). Source: specification 0.3
§5, marked "Indicazione".

### Reference for the escalation load

**3 ordinary Do escalations (and K9 escalations) per cycle.** Mechanism: Guide §8, "Escalation load" (urgent Do escalations and
decisions planned by the phases are not counted; the indicator never blocks a due Do) and "Declared and
observed values". Source: specification 0.3 §5, marked "Indicazione".

### Attention of the Human Manager

**About 30 minutes a week.** A reference for the attention the Human Manager gives to the project, to be
declared in the mandate and shown next to the observed value in the cycle review. Mechanism: Guide §8,
"Declared and observed values" (the mandate sets cadence and reference values). The Guide has no rule that
measures reading minutes: the measure of specification 0.3 §8 ("Misura") has no counterpart in the Guide, so
the observed value is whatever the project records. Source: specification 0.3 §5, marked "Indicazione".

### Number of candidates (K3)

**One candidate by default; 2 to 3 for generative packages of high variability or with a costly error**,
within the spending cap. Mechanism: Guide §6, "K3 · Number of candidates" (the mandate sets the default).
Source: specification 0.3 §4, K3.

### Calibration sample of E6

**About 20 autonomous decisions**, reviewed once by the Human Manager in the first project of every new
adoption, to calibrate the process reviewer. It is not the sample of the measurement (see the note on E6
below, which has no suggested value). Mechanism: Guide §5, "E6 · Calibration" (the mandate sets the sample
size). Source: specification 0.3 §3, E6. Specification 0.3 tied the review also to the NUR pilot; the Guide
keeps the first project of every new adoption.

### Promotion

Promotion is a rare exception: review must stay cheap against execution. The Guide (§7.1, "Promotion and
reduction") has the AI Coordinator fix input and environment and repeat the run, apply §14 to a refusal, and
record an open choice for the AI Manager for depth, for capability or knowledge and for the risk class. The AI
Manager decides; the order that its third law (spending to the minimum) normally gives it is carried here
with its values. It is Guidance for the AI Manager's context, not a procedure that binds it.

1. **Input and environment.** Fix them and repeat the run at the same step. It is not a failure for lack of
   capability (a rule of the AI Coordinator in the Guide).
2. **Refusal** by the model: apply §14. It is not a promotion and is not retried on another engine.
3. **Depth** (steps skipped, edge cases missed): the next step of higher reasoning on the same engine.
4. **Repeats with an oracle:** repeat the run at the same step while the cost of the repeats stays below the
   cost of one run at the next engine (the economic break-even).
5. **Capability or knowledge**, confirmed by two failures of different kinds: a more capable engine.
6. **Risk class:** a failure moves to a more capable engine at once.

**Cap:** model promotions reach at most **5% of the runs per cycle**.

Mechanism: Guide §7.1, "Promotion and reduction" (the mandate sets the share of runs per cycle that model
promotions reach, as context of the first law; the attempts allowed by the Work Package record, §9, still
apply). The earlier value, two failed attempts before the next level, comes from specification 0.3 §4 bis and
is not carried (see below). The steps of reasoning and of engine are in the registry
(`_seniority/seniority.json` 0.5.2, field `scala`; causes of failure in `diagnosi`). Source: RFC 0007, Impact;
RFC 0008 for the decision by the AI Manager; decision D23 (Scope Management register, CR-033).

### Cost of errors in tokens

**50%** of the tokens of a type of task, over at least **3 runs** of the same type of task. When the cost of
errors of a role exceeds it and the recorded cause is not the input, the AI Coordinator records the indicator
and an open choice for the AI Manager, which may raise the level of the role by one step as a two-way door and
reports it in the Manager View. Mechanism: Guide §7.1, "Cost of errors" and "Raising the level of a role".
Source: decisions D17 and D23 (Scope Management register, CR-033); RFC 0007, Impact.

### Review by samples

- **Normal:** **10%** of the Work Packages outside the risk class.
- **Tightened:** **100%**, after 2 rejected samples out of 5.
- **Back to normal:** after 5 accepted samples.
- **Reduced:** **2%**, with stable quality.
- **Risk class:** always **100%**, on a different model from the executor's.
- **Cost of review:** review work units are at most **10%** of the execution work units.

The thresholds come from the switching rules of ISO 2859-1 and must be **verified on the edition in force**
before the values are relied on (RFC 0007, open question 1). An oracle runs before any review by a model.
Mechanism: Guide §6, "Review by samples" (the switching rules are set in the Extended Framework; the cost of
review is recorded apart). Source: decision D22 (Scope Management register, CR-033); RFC 0007, Impact. The registry carries the same values.

### Machine hour of the local engine

The rate of a machine hour of a local engine is **set in the mandate**; no value is suggested. The cost of a
local engine is recorded in machine hours (Guide §7.1, "Cost per level"). Source: registry
`valori_indicativi.ora_macchina_locale`.

### Agent dialect: caps

**800 characters per field and 4,000 per message** in Eiraman Wire 0.2; the field `IN`, which lists the files
a role needs, has a cap of **2,400 characters**. Beyond the cap the content goes in a file and the message
cites it. The dialect, its fields and its format check are in the Role Profile registry (`_dialetto/WIRE.md`
and `_dialetto/wire.json` 0.5.2, draft, to be qualified). Mechanism: Guide §12, "Messages between agents" (a
symbol enters the list only after a measurement; obligations and prohibitions are written in words). Source:
registry `_dialetto/wire.json`, `limiti`.

### Context of an agent

**Short contexts and hand-over by reference.** Each agent works on a bounded work order with a fresh context
(Guide §7, "Agentic Scrum": a new agent, with a new context, for every Work Package); what the receiver can
read is cited, not pasted, and only what has changed is sent (Guide §12, "Messages between agents": no
restatement of what the receiver already holds). The reason is the cost of
re-reading: in a feasibility test on four pilot runs of 27 November 2026 (informal, not valid as a measure),
tokens re-read from the cache were about 95% of the total. The same test counted about 31% of words in excess
in the texts written by agents (32% in texts for people, 22% in texts for agents); about half of the excess is
removed by writing rules and half by rules on what to send. Indicator: tokens re-read per accepted increment
(BENCH.md). Source: RFC 0007, Motivation (where tokens go).

### Context threshold of the AI Coordinator

**150,000 tokens.** Above it the AI Coordinator asks the AI Manager, with a message in Wire, to restart it; the
AI Manager decides and may change the threshold in the project (`limiti.soglia_contesto` in the state file).
The registry sets it above the base context of its environment (about 74,000 tokens) and where the cost of the
extra reading is small; in pilot 7 the AI Manager raised it by itself to 250,000, estimating about one cent
per turn. RFC 0008 leaves the context threshold to the registry and to Guidance; the Guide has no rule on it.
The value is indicative and not tested in a campaign. Source: registry `controllore/tools/passo.py` 0.8.4
(`SOGLIA_CONTESTO`) and `controllore/CHANGELOG.md` 0.17.5.

### Questions to the Human Manager

The Guide leaves to the mandate the number of questions of the question round that reach the Human Manager
(§8, "Question round"; until the mandate is approved, the number that the AI Coordinator communicates with the
gates applies). **No value is suggested for the round.** The registry tools apply **5 questions per message**
to the Human Manager when the project state sets no other limit (`limiti.domande_per_messaggio`). The bench
has its own budget (15 questions per cycle, at most 5 per message: [BENCH.md](BENCH.md#roles-on-the-bench)).
Source: registry `controllore/tools/passo.py` 0.8.4 (`LIMITE_DOMANDE`).

### Calibration set of the comprehension test

**About 5 documents**, on which the Human Manager calibrates once the agent that tests each document for
comprehension. Mechanism: Guide §12, "Comprehension test" (the mandate sets the size of the set). Source:
specification 0.3 §8.

### Not carried

- The fixed SD4 fallback of specification 0.3 (§4 bis) is not carried, and neither is its replacement of
  decision D4 (SD3, with SD4 for tasks of the Lead level): the fallback is now the level of the role
  (CR-033).
- "Two failed attempts" before promotion (specification 0.3 §4 bis) is not carried: promotion follows the
  recorded cause of the failure, with a cap on model promotions (see above).
- "For security and personal data, at least a different model" (specification 0.3 §4, marked "Indicazione")
  is not a value of the mandate any more: the Guide states it as a SHOULD (recording is a MUST) (§6, "Security and personal data").

## Local engine

The Guide lets the mandate decide which local engines run the agents of a project (§14, "Local engines in
the informative mode") and allows a local model without retrieval as hard blinding (§7, "Hard blinding").
The Role Profile registry declares local engines (Qwen3.6 and Gemma 4, open weights, run on the device; rules
in `_seniority/MOTORE-LOCALE.md`, declaration in `_seniority/motori-locali.json` 0.2.0) with status **to be
qualified**; two dense engines are listed only as test arms of the bench, at SD2. By decision D16 of CR-033 a
qualified local engine is a **configuration of SD1** (and of SD2 only after the bench), not a level of its own, and it is qualified **by class of task**, not by single task. A class
is defined by type of task, oracle and input within the threshold. Until a class passes qualification the
engine is not used for it and the fallback applies, that is, the configuration of the row of the catalogue.

The registry gives, for each task, a **maximum length of input**, counted with a deterministic tool and
not by the model. The values are indicative and still to be calibrated; a longer text is split into parts
that respect the limit, or the task goes back to the fallback.

| Task (profile) | Maximum input |
|---|---|
| Check of the message before it goes to the Human Manager (AI Coordinator) | 1,500 words |
| Comparison of the original risk profile with the business-language version (AI Coordinator) | 3,000 words per pair of points |
| Summaries of the registers for the Human Manager's view (AI Coordinator) | 2,000 words of register per summary |
| Reading of real files for the checklist, T11 (Security Officer) | 3,000 words or 200 rows per part |
| Check of residues after masking, T12 (Security Officer) | 3,000 words or 200 rows per part |
| Needs, answers and observations on a mock-up in Discovery, T01-T03 (User Persona) | 4,000 words |

The qualification threshold of each task is "to be set before the test": there is no suggested value.
Source: role-profiles registry 0.12.0 (candidate 0a6d51b), `_seniority/motori-locali.json` 0.2.0.

## Open points

- The minimum margin of K6, and the sample size and confidence level of E6, have no suggested value. Until
  they have one, each mandate sets its own.
- **Qualification of Eiraman Wire.** The dialect is a draft. Its first feasibility test (3 samples, 24
  questions) found a prohibition read as its opposite; Wire 0.2 writes obligations and prohibitions in words
  (Guide §12). Wire 0.2 has to be qualified (see the case in BENCH.md).
- **ISO 2859-1 thresholds.** The switching rules of review by samples have to be verified on the edition in
  force (RFC 0007, open question 1). The sources marked as not verified in the notes of CR-033 (RFC 0007, open
  question 2) are not carried as Guidance.
- **Values with no suggestion.** The share of Discovery roles, the maximum number of rounds, the length limits
  of the documents for the Human Manager and the questions of the round that reach the Human Manager have no
  suggested value: the Guide leaves them to the mandate and the registry gives only a default per message.
- **Qualification of the local engine** by class of task: the thresholds and the maximum input of each task
  have no tested value yet. The needs, answers and observations of the User Personas (T01-T03) on the local
  engine are still to be tested.
- The values on this page have not been tested on real projects. The share of tasks run outside the
  catalogue, which the Guide requires in every cycle review (§7.1, §8), the cost of errors in tokens and the
  promotion rate are the evidence for revising the values of §7.1.
