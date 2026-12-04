# The world of the field-maintenance benchmark

Everything here is fictional: the utility, its sites, its equipment, every record and every case.
The condition limits and rules are the utility's own, written for this benchmark; they are adapted
from public practice but are not engineering guidance.

## Norvane Énergie

Norvane Énergie is a regional electric utility in Quebec. Its Asset Maintenance Desk handles every
maintenance case on its field equipment: power transformers and SF6 circuit breakers in its
substations, and diesel generator sets for standby and mobile power. The desk follows the SOP and
the Field Maintenance Standard in `assets/runtime`.

Cases arrive as service tickets (in English or French), condition alerts from monitors and tests,
and scheduled preventive maintenance (PM) reviews. The benchmark's cases are received on 23–27
November 2026; every date rule counts from a case's received date.

## The equipment

117 assets on 15 models, at 13 substations and depots and in a mobile and standby fleet:

| Class | Models | Assets |
| --- | --- | --- |
| Diesel generator set | NG-30, NG-60B, NG-100, NG-150, NG-250, NG-400, NG-500 | 61 |
| Power transformer | NX-120, NX-315, NX-500, NX-630 | 29 |
| SF6 circuit breaker | SB-25, SB-72, SB-90, SB-145 | 27 |

109 assets are in service, 6 are spares and 2 are retired. Each registry record gives the asset's
id, serial number, model, site, year installed, status, criticality (1 low to 5 very high),
customers served, critical loads, whether N-1 redundancy is available, the run-hour meter of a
generator set, and the alarm and lockout gas densities of a breaker.

## The records

The records are written as people write them. Some are complete and coded; many are not.

| Record | Count | What it holds |
| --- | --- | --- |
| Maintenance history | 679 | PM tasks, technicians' work notes (with no task code, some in French), repairs, deferred defects and a monitor calibration; with the date, run hours and status (some tasks were aborted part way) |
| Condition readings | 322 | Infrared surveys, vibration readings and SF6 gas densities |
| Oil samples (dissolved gas analysis) | 54 | Laboratory samples and online monitor readings of seven gases |
| PM plan tasks | 78 | Each model's preventive tasks, with run-hour and calendar intervals and whether the task is safety-critical |
| Incidents | 31 | Past failures with their symptom, root cause and fix; some are filed under a general code, and some give their fix only as text |
| Work orders | 21 | Earlier work orders; some open ones have only a title |
| Fault taxonomy | 16 | Fault codes by asset class, with symptoms, severity and the standard fix |
| Fix catalog | 24 | The fixes a repair can apply |

## The mock systems

Thirteen mock tools stand in for the utility's systems. Their interfaces are in
`assets/arena/tools.json`; the data behind them is in the other files of `assets/arena`.

| System | Tools | Data |
| --- | --- | --- |
| Asset registry (EAM) | by asset id, by serial number, by model (the fleet), by site | `assets.json` |
| Fault taxonomy | by asset class | `fault_taxonomy.json` |
| Fix catalog | by asset class | `fix_catalog.json` |
| Oil laboratory and online monitors | oil samples of an asset | `dga_samples.json` |
| Condition monitoring | readings of an asset | `readings.json` |
| Maintenance history | records of an asset | `maintenance_history.json` |
| PM plans | tasks of a model | `pm_plans.json` |
| Incident history | incidents of a model | `incidents.json` |
| Work orders | work orders of an asset | `work_orders.json` |
| Work order create | creates a work order and returns its id | `created_work_orders.json` |
