# Norvane Énergie — Field Maintenance Case Handling (SOP)

Norvane Énergie is a regional electric utility. Its Asset Maintenance Desk handles every
maintenance case on the utility's field equipment: power transformers and SF6 circuit breakers
in its substations, and the diesel generator sets that provide standby and mobile power.

A **maintenance case** is one of three kinds:

- **Service ticket**: a person reports a problem with one asset (a field technician, an
  operator, a site contact). Tickets may be written in English or French.
- **Condition alert**: a monitoring system or a test result shows a reading on one asset that
  needs review (dissolved gas analysis, infrared thermography, vibration, SF6 gas density).
- **Scheduled PM review**: the periodic review of one asset against its preventive maintenance
  (PM) plan.

Every case is handled the same way, in the order below. The decision rules are in the
**Field Maintenance Standard** (FMS), a compliance policy. Dates in a case are counted from
the case's received date, never from today's date. A due date that has already passed by the
time the case is worked is still its due date: record it and create the work orders with it.

## 1. Ingest the case and resolve the asset

Read the case. Find the asset in the asset registry by its asset id. If the asset id does not
match an asset, or the case gives none, use the serial number or the site and description given
in the case to find it (FMS section 2). Record the asset's id,
class, model, criticality, N-1 redundancy, and (for generator sets) its run hours.

## 2. Classify the fault and check for a duplicate

For a service ticket or a condition alert, classify the problem with a fault code from the
fault taxonomy for the asset's class (FMS section 3), and record whether the case reports an
immediate hazard to people (FMS section 3.1). Check the asset's open work orders: a
case that repeats an open work order is a duplicate (FMS section 4). A scheduled PM review has
no fault code.

## 3. Assess the condition and the maintenance due

Get the asset's condition history and maintenance history and evaluate them by FMS
section 5: the dissolved gas analysis of an oil-filled asset, the latest infrared survey, SF6
gas density, vibration, and the data-quality problems in any of them. For a scheduled PM
review, evaluate which PM tasks are due by FMS section 7.

## 4. Correlate prior incidents and the fleet

For a service ticket or a condition alert, find the prior incidents of the same failure
on the same model, decide whether they form a fleet pattern, find the proven fix, and find the
units of the fleet that need an inspection campaign (FMS section 6).

## 5. Decide the maintenance action

Decide the action for this asset, its priority and due date, whether a reliability engineer
must approve it, the tasks to bundle into one visit, and the fleet inspection campaign
(FMS sections 8 to 10).

## 6. Create the work orders

Create the work order for the asset in the EAM when the action calls for one, and one
inspection work order for each campaign unit. Record the work order numbers. Do not create a
work order for a duplicate case or when no action is needed. When a reliability engineer must
approve the case, record that; the engineer approves the work orders in the EAM after they are
created, so do not wait for the approval.
