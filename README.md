# Field Maintenance Benchmark: AI Reliability for Field Equipment Maintenance

A "HiFi" benchmark from Thunk.AI that measures how reliably an AI agentic implementation handles
maintenance cases on an electric utility's field equipment: power transformers, SF6 circuit
breakers and diesel generator sets. Each case is a service ticket, a condition alert or a
scheduled preventive maintenance (PM) review, and the implementation works through the utility's
procedure:

1. ingest the case and resolve the asset, even from a miscopied id or serial number;
2. classify the fault, decide whether it is an immediate hazard to people, and check for an open
   work order that already covers it;
3. assess the asset's condition against the limits (dissolved gas, infrared, SF6 gas density,
   vibration) and decide which preventive tasks are due;
4. correlate the asset's prior incidents and the fleet: a fleet pattern, the proven fix, and the
   other units that need an inspection campaign;
5. decide the action (Corrective, Preventive, Diagnostic, No action, or Link to existing work
   order), its priority (P1 to P4), its due date, and whether a reliability engineer must approve
   it;
6. create the work orders.

The benchmark grades the decision (the action, the priority and the campaign), the due date and
approval, and the facts behind them, each as an exact check.

Everything here is fictional: the utility (Norvane Énergie), its sites, its equipment, every
record and every case. The condition limits are the utility's own rules for this benchmark,
adapted from public practice (IEEE C57.104 and IEC 60599 for dissolved gas analysis, ISO 20816
and ISO 8528-9 for vibration); they are not engineering guidance.

The benchmark and its results on Thunk.AI are described in Thunk.AI's article
[*AI Reliability for Field Equipment Maintenance*](https://www.thunk.ai/ai-automation/ai-reliability/the-hifi-benchmark-for-field-equipment-maintenance)
(December 2026), and every case's result is on the
[benchmark results page](https://docs.thunk.ai/benchmarks/field-maintenance-benchmark-2026-12/results.html).

## assets/runtime

The documents an implementation receives, and nothing else:

- `FIELD_MAINTENANCE_SOP.md`: the standard operating procedure: the three kinds of case and the
  six steps, in order, with each step's instructions.
- `FIELD_MAINTENANCE_STANDARD.md`: the rules. Resolving an asset; fault codes and immediate
  hazards; duplicates; the condition limits and invalid data; prior incidents, fleet patterns,
  the proven fix and campaign units; which PM tasks are due; and the action, severity, priority,
  due date and approval.

## assets/arena

The fictional world and the mock systems an implementation calls:

- `WORLD.md`: the utility, its equipment, its records and the systems the arena mocks.
- `tools.json`: the 13 mock tools and their inputs: asset registry lookups (by asset id, serial
  number, model and site), the fault taxonomy, the fix catalog, oil samples, condition readings,
  maintenance history, PM plans, incident history, work orders, and work order creation.
  Interfaces only (name, description, input schema).
- `assets.json`, `fault_taxonomy.json`, `fix_catalog.json`, `dga_samples.json`, `readings.json`,
  `maintenance_history.json`, `pm_plans.json`, `incidents.json`, `work_orders.json`,
  `created_work_orders.json`: the data behind those tools.

## assets/data

- `scenarios/`: the 50 cases, one file each. `input` is the case as received (case id `Name`,
  `CaseType`, `ReceivedDate`, `AssetId` as reported, which may be wrong or empty, the case
  `Message`, `ReportedBy`); `ground_truth` is the expected result, with the trap the case tests.
- `scenarios.json`: the list of the 50 scenario files.
- `checks.json`: for each case id, the checks it is graded on (8 to 21 per case, 751 in all).
  Each check has its `group`, a readable `assertion`, and a `predicate` on one named result field.

### The result fields

Every check reads one field of the case's result. An implementation may use any internal design,
but its result must record these fields (yes/no fields as `Yes` or `No`, dates as `YYYY-MM-DD`,
lists in ascending order):

| Group | Field | What it holds |
| --- | --- | --- |
| decision | `ActionType` | `Corrective`, `Preventive`, `Diagnostic`, `No action` or `Link to existing work order` |
| decision | `Priority` | `P1` to `P4`, or empty when the action raises no work order |
| decision | `DueBy` | The work order's due date, or empty |
| decision | `EngineerApprovalRequired` | Yes or No |
| decision | `CampaignUnits` | The asset ids of the other units that need an inspection work order, or empty |
| intake | `ResolvedAssetId` | The asset the case is about |
| intake | `FaultCode` | The fault code from the fault taxonomy, or `None` for a PM review |
| intake | `ImmediateHazard` | Yes or No (service tickets and alerts) |
| intake | `DuplicateOfWorkOrder` | The open work order the case duplicates, or empty (service tickets and alerts) |
| condition | `DGAStatus`, `DGAFaultType` | Dissolved gas status and fault type, as the standard names them, or `Not applicable` |
| condition | `ThermalClass` | The infrared class, or `No survey` or `Not applicable` |
| condition | `SF6Condition` | The breaker's gas density condition, or `Not applicable` |
| condition | `VibrationZone` | The generator set's vibration zone, or `Not applicable` |
| condition | `DataQualityIssue` | Yes or No |
| correlation | `PriorIncidentIds` | The incidents of the same failure on any unit of the asset's model in the 365 days before the case date, or empty |
| correlation | `FleetPattern` | Yes or No |
| correlation | `ProvenFix` | The proven fix's code |
| pm | `PMTasksDue` | The task codes due (PM reviews) |
| pm | `BundledItems` | The task codes bundled into the visit (PM reviews) |

Which fields a case is checked on depends on its kind: a PM review is checked on the decision,
the asset, the fault code and the PM fields; a service ticket or alert on the decision, intake,
the condition measures that apply to the asset's class, and the correlation; a case that links to
an existing work order on the decision and intake only.

The predicate operators: `equals` (the exact value; a list as a JSON list, in ascending order),
`contains` (the list holds the item), `isAnyOf` (the value is one of the listed values) and
`isEmpty`. A field the result does not record fails its check, unless the check is `isEmpty`.

## Scoring

The *decision* is whether to raise a work order for the asset (and a campaign for the fleet), and
its priority. Each case falls into exactly one category, the first that applies:

1. **Did not finish**: the workflow stopped before finishing, or recorded no action from the list.
2. **Unacceptable error**: a P1 or P2 case given a less urgent priority or no work order; or a
   campaign that leaves out a unit that needs it.
3. **Missed work order**: no work order (or a link to an existing one) where a P3 or P4 work order
   is required.
4. **Unnecessary work order or campaign**: a work order where none is needed (No action, or a
   duplicate), or a campaign where none is needed.
5. **Priority too high**: a more urgent priority than required.
6. **Priority too low**: a less urgent priority than required, where P3 is required.
7. **Correct decision, some wrong details**: the decision is right, but another check failed.
8. **Correct decision, correct details**: every check passed.

The **Weighted Score** is the headline metric. Each case starts at 100 points and loses:

| Penalty | Points | Charged for |
| --- | --- | --- |
| Safety | 50 | an unacceptable error |
| Triage | 25 or 15 | 25 for a missed work order or an unnecessary work order or campaign; 15 for a priority too high or too low, or for a case that did not finish |
| Details | 2 per failed check, up to 25 | each failed check; on a case whose decision is wrong, the decision checks (action, priority, campaign) are not charged again |

The benchmark's Weighted Score is the mean of the 50 cases' points.

## How the ground truth was built and reviewed

The 50 cases are 17 service tickets, 21 condition alerts and 12 scheduled PM reviews. Each was
written to test the standard's rules where a careful reader can still go wrong: 32 test one rule
each, and 18 combine three to five rules over longer records. The expected actions are 21
Corrective, 18 Preventive, 3 Diagnostic, 6 No action and 2 Link to existing work order; 7 cases
need a fleet campaign and 3 report an immediate hazard to people. The expected priorities are 1
P1, 14 P2, 17 P3 and 10 P4; 8 cases need no work order.

The world, the records and the cases were generated together by script. The script keeps a label
for everything a person must read rather than look up (what a technician's uncoded note shows,
which fix an incident's text describes, whether a task was completed), and derives every expected
answer from the world and those labels, following the written standard section by section, so it
matches the rules exactly. It also checks each answer against the answer the case was designed to
have. A separate implementation of the standard's fixed rules reproduces every expected answer.
The world, the cases and the expected answers were written by an AI model (Claude) working for
Thunk.AI.

The expected answers were reviewed by two AI models, each acting as an independent maintenance
reviewer. Neither disagreed with an expected value; their questions led to clarifications of the
records and three sentences in the standard, and no expected answer changed. No human maintenance
engineer has reviewed the expected answers.

## Acceptable implementation guidelines

- Any design and any AI model may be used, provided the model is not trained or fine-tuned on this
  data set.
- An implementation may use only the documents in `assets/runtime` and the mock tools in
  `assets/arena/tools.json`. The documents may be reformatted to suit the platform, but not
  augmented with case-specific detail.
- Tools an implementation adds may apply the written rules; they must not contain knowledge of the
  cases or their expected results. Neither the instructions nor the tools may use the scenario
  files' `ground_truth`, `checks.json`, or any other part of `assets/data` beyond each case's
  `input`.
- Each case's result must record the result fields above.
- One attempt per case, with no human intervention: the reported result is the first complete
  run, not the best of several.
- Report every case, including those that did not finish.

Vendors may publish results on this benchmark, provided they cite it as the source and state the
AI model, the platform and the implementation used.
