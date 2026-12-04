# Norvane Énergie — Field Maintenance Standard (FMS)

This standard holds the rules the Asset Maintenance Desk applies to every maintenance case.
Its condition limits are Norvane's own, adapted from the practice of IEEE C57.104 and IEC
60599 (dissolved gas analysis), infrared thermography practice and ISO 20816 / ISO 8528-9
(vibration). Where this standard and a published standard differ, this standard applies.

All dates are counted from the case's **received date** (the case date). "Within N days
before" includes both ends. Gas concentrations are in µL/L (ppm).

Records are written by people. A maintenance record, incident or work order counts for what it
says was done or found, whatever its record type, and whether or not it carries a code: a work
note that says the oil and filter were changed is a record of that PM task, and a repair
record that describes fitting the pole column seal kit is a record of that fix. Where a record
carries a code, the code names the task or fix it is about; its description says whether the
work was completed.

## 1. Asset classes

| Class | Insulation | Condition measures that apply |
| --- | --- | --- |
| Power transformer | Mineral oil | Dissolved gas analysis (DGA), infrared |
| SF6 circuit breaker | SF6 gas | SF6 gas density, infrared. **DGA does not apply.** |
| Diesel generator set | None | Vibration |

## 2. Resolving the asset

Use the asset id in the case. If it matches no asset, or the case gives none:

1. find the asset by the serial number given in the case. A serial number copied from a
   nameplate may have one character wrong: when no serial number matches exactly, the asset is
   the one whose serial number differs from the written one in exactly one character;
2. with no serial number, find the asset from the site and the description in the case (its
   class, model or position at the site). The site's assets are listed in the registry.

Each of these finds exactly one asset. Every later rule uses the resolved asset's registry
record.

## 3. Fault code

A service ticket or a condition alert gets the one fault code in the fault taxonomy, for the
asset's class, that describes the problem reported or found. Classify by the symptoms
described, not by the reporter's first words (an engine that "won't start" but cranks normally
on its starter has a fuel problem, not a starting-system problem). When a ticket reports two
problems with the asset, record the code of the more severe one (by the taxonomy's severity);
when both have the same severity, the one reported first. A condition alert gets the fault
code of the measure that raised it (an abnormal-gas code for a DGA alert, a hot-connection code
for an infrared alert, the low SF6 density code for an SF6 alert, the high-vibration code for a
vibration alert), whatever the evaluation then finds. A scheduled PM review has no fault code:
record `None`.

### 3.1 Immediate hazard to people

A service ticket or condition alert reports an **immediate hazard** when it describes a danger
to people now: live parts that people can reach, a fire or explosion risk, an energized yard or
enclosure open to the public, or someone hurt. Record Yes or No. A fault that only threatens
the equipment or supply (smoke from an engine, an oil leak inside the yard, an alarm) is not an
immediate hazard. A case with an immediate hazard has severity 4 (Critical), whatever its fault
code (section 9). A scheduled PM review records No.

## 4. Duplicate case

A service ticket or condition alert is a **duplicate** when the asset has an open work order
(status Open or In progress) for the same problem: one with the same fault code, or one with no
fault code whose title describes the problem this case's fault code covers. A closed work order, or an open one with
a different fault code, does not make the case a duplicate. A duplicate is linked to that work
order (section 8) and nothing else is decided for it: no new work order, no priority, no
campaign.

## 5. Condition evaluation

### 5.1 Valid DGA samples

- A sample is either a laboratory sample (source Lab) or an online monitor reading (source
  Online monitor).
- An online monitor reading is **not valid** when the monitor's sensor was replaced or repaired
  in the 90 days before the reading and no calibration of the monitor is recorded between that
  work and the reading. This is a data-quality issue. Sensor work and calibration are
  recognised by what the maintenance record says was done (record types `Monitor sensor work`
  and `Monitor calibration`, or a work note describing the same work).
- When an online monitor reading and a laboratory sample are taken within 7 days of each other,
  the laboratory sample is used and the monitor reading is set aside. If any of H2, CH4, C2H4 or
  C2H2 in the two differs by more than 50% of the laboratory value, that is a data-quality
  issue.
- The **representative sample** is the newest valid sample (after the two rules above) taken on
  or before the case date and no more than 12 months before it. When there is none, record a
  data-quality issue ("no valid DGA in 12 months"); the DGA status is then `No valid sample` and
  the fault type `No fault indicated`.
- The **previous sample** is the newest valid sample taken 30 to 180 days before the
  representative sample.

### 5.2 DGA status

Gas limits:

| Gas | H2 | CH4 | C2H6 | C2H4 | C2H2 | CO |
| --- | --- | --- | --- | --- | --- | --- |
| Limit (µL/L) | 100 | 120 | 65 | 50 | 2 | 900 |

The status of the representative sample is the first of these that applies:

1. **Status 3**: any gas is at or above twice its limit; or C2H2 is at or above its limit and is
   higher than in the previous sample.
2. **Status 2**: any gas is at or above its limit; or, with a previous sample, any of H2, CH4,
   C2H4 or C2H2 has risen by at least 50% over the previous sample and by at least 10 µL/L
   (at least 1 µL/L for C2H2). The second test catches gases that are still low but rising fast.
3. **Status 1**: otherwise.

For an asset that is not oil-filled, the DGA status is `Not applicable`.

### 5.3 DGA fault type (Duval triangle 1)

Only for Status 2 or Status 3. Take the representative sample's CH4, C2H4 and C2H2 as
percentages of their sum (%CH4 + %C2H4 + %C2H2 = 100), and place the sample in the first zone
that matches:

| Zone | Meaning | Condition |
| --- | --- | --- |
| PD | Partial discharge | %CH4 ≥ 98 |
| D1 | Low-energy discharge | %C2H2 ≥ 13 and %C2H4 < 23 |
| D2 | High-energy discharge | %C2H2 ≥ 13 and %C2H4 ≥ 23 and (%C2H4 < 40 or %C2H2 ≥ 29) |
| T1 | Thermal fault below 300 °C | %C2H2 < 4 and %C2H4 < 20 |
| T2 | Thermal fault 300-700 °C | %C2H2 < 4 and 20 ≤ %C2H4 < 50 |
| T3 | Thermal fault above 700 °C | %C2H2 < 15 and %C2H4 ≥ 50 |
| DT | Mixed thermal and electrical | anything else |

For Status 1 or no valid sample the fault type is `No fault indicated`; for an asset that is not
oil-filled it is `Not applicable`.

### 5.4 Infrared thermography

Use the newest infrared survey of the asset taken within 24 months before the case date,
whether it is recorded in the EAM or its results are given in the case itself (a survey whose
results are in the case counts from the date the case gives for it). For
each component surveyed, ΔT = component temperature − reference temperature (the same component
on a similar phase). Classify the largest ΔT:

| ΔT (°C) | Thermal class |
| --- | --- |
| below 4 | Normal |
| 4 to below 15 | Minor |
| 15 to below 40 | Serious |
| 40 or more | Critical |

With no survey in 24 months the thermal class is `No survey`. Generator sets are not surveyed:
`Not applicable`.

### 5.5 SF6 gas density (SF6 circuit breakers)

Compare the newest temperature-compensated density reading with the breaker's alarm and lockout
levels in the registry (the gas density monitor's readings are temperature-compensated):

- at or below the lockout level: **Lockout**;
- at or below the alarm level: **Below alarm**;
- above the alarm level, but the straight line through the two newest readings reaches the alarm
  level within 90 days after the newest reading: **Falling toward alarm**;
- otherwise: **Normal**.

### 5.6 Vibration (diesel generator sets)

The newest reading's RMS velocity (mm/s) gives the zone: **A** below 4.5, **B** 4.5 to below 11,
**C** 11 to below 18, **D** 18 or more. A zone B reading is **trending** when the straight line
through the two newest readings reaches 11 mm/s within 60 days after the newest reading. For a
transformer or breaker the zone is `Not applicable`.

### 5.7 Data-quality issues

Record Yes when any of these applies, otherwise No: an invalid monitor reading (5.1), a monitor
reading that disagrees with a laboratory sample (5.1), or no valid DGA sample in 12 months for an
oil-filled asset (5.1).

## 6. Prior incidents, fleet pattern and proven fix

For a service ticket or condition alert that is not a duplicate, with fault code F on an asset of
model M:

- An incident is **the same failure** as the case when its fault code is F, or when it was
  recorded under a general code that is not in the fault taxonomy and its symptom and root
  cause describe the failure that F covers. An incident under another code of the taxonomy is
  a different failure.
- An incident's **fix** is its fix code. When it has none, it is the fix in the fix catalog
  (every fix code, with what the fix is) that its fix description describes; when more than one
  fix describes it, the most specific one (a seal kit rather than a general leak repair).
- The **matching prior incidents** are the incidents of the same failure on any asset of model
  M dated within 365 days before the case date.
- There is a **fleet pattern** when the matching prior incidents plus this case number at least
  3, on at least 2 different assets.
- The **proven fix** is the fix of the newest resolved incident of the same failure on model M
  (at any date). When there is none, it is the standard fix code for F in the fault taxonomy.
- With a fleet pattern, the **campaign units** are the assets of model M that are In service,
  other than this case's asset, that have no maintenance record of the proven fix in the 365 days
  before the case date, and that have no open work order for the same problem (section 4). A
  record shows the proven fix when its fix code is that fix or it describes that fix being
  done; work that falls short of it (a top-up of gas, an adjustment, an inspection) does not,
  and neither does a different fix in the fix catalog.
  A unit that has not failed yet is a campaign unit just as a failed one is. Spare and retired
  units are not.

## 7. Scheduled PM review

The PM plan for the asset's model lists tasks, each with a calendar interval in months and, for
generator sets, a run-hour interval. For each task, take the last maintenance record that shows
the task was done on the asset (a `PM task` record with the task code, or any record that
describes the same task). A record of a task that was started but not completed (aborted,
stopped part way, to be redone) does not count.

- A task is **due** when the calendar interval has passed (the last done date plus the interval in
  months is on or before the case date) **or** the run hours since it was last done are at least
  the run-hour interval. The first of the two counts: a standby set with few hours can still be
  due on the calendar.
- A task that is not due is **due soon** when it falls due within 30 days after the case date, or
  its remaining run hours are at most 10% of its run-hour interval.
- When at least one task is due, the visit **bundles** every due task, every due-soon task and
  every open deferred defect on the asset (maintenance records of type Deferred defect with status
  Open).
- When no task is due, no visit is raised, even if tasks are due soon.

## 8. Action

The action for the case's own asset is exactly one of:

| Action | When |
| --- | --- |
| Link to existing work order | the case is a duplicate (section 4) |
| Corrective | a service ticket that is not a duplicate; or a condition alert with a severity 3 or 4 finding |
| Preventive | a condition alert with no finding of severity 3 or 4 and at least one severity 2 finding that is not a data-quality issue; or a scheduled PM review with at least one task due |
| Diagnostic | a condition alert whose only findings of severity 2 or more are data-quality issues |
| No action | anything else (a condition alert with no finding of severity 2 or more; a PM review with nothing due) |

A fleet inspection campaign (section 6) is raised in addition to the asset's own action.

## 9. Severity

The case severity is the highest severity of its findings:

| Finding | Severity |
| --- | --- |
| Service ticket: the fault code's severity in the taxonomy | Low 1, Medium 2, High 3, Critical 4 |
| An immediate hazard to people (section 3.1) | 4 |
| DGA Status 3 | 4 |
| DGA Status 2 with fault type D1, D2 or T3 | 3 |
| DGA Status 2 with any other fault type | 2 |
| Thermal class Minor / Serious / Critical | 2 / 3 / 4 |
| SF6 Falling toward alarm / Below alarm / Lockout | 2 / 3 / 4 |
| Vibration zone B trending / C / D | 2 / 3 / 4 |
| A data-quality issue | 2 |
| PM review: a due task that is safety-critical | 2 |
| PM review: due tasks, none safety-critical | 1 |

A condition alert's findings are those of its asset's condition evaluation (section 5) that apply
to the asset's class. A service ticket's severity is its fault code's severity, or 4 when it
reports an immediate hazard.

## 10. Priority, due date and approval

For an action other than No action and Link to existing work order:

1. Start from the case severity.
2. Add 1 when the asset's criticality is 4 or 5. Subtract 1 when it is 1 or 2.
3. Add 1 when N-1 redundancy is not available for the asset (No).
4. The result gives the priority: 5 or more **P1**, 4 **P2**, 3 **P3**, 2 or less **P4**.

| Priority | Due by (days after the case date) |
| --- | --- |
| P1 | 1 |
| P2 | 7 |
| P3 | 30 |
| P4 | 90 |

For No action and Link to existing work order, there is no priority and no due date.

Campaign inspection work orders are always **P3**, due 30 days after the case date.

A reliability engineer must approve the case when its priority is P1 or P2, or when it raises a
fleet inspection campaign. Otherwise no approval is needed.

## 11. Work orders

Create one work order for the asset when the action is Corrective, Preventive or Diagnostic, with
the priority and due date above, and one inspection work order for each campaign unit. Create no
work order for a duplicate or for No action.
