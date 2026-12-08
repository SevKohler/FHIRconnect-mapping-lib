## What?

This maps the HL7 International Patient Summary (IPS) to openEHR.

Template: International Patient Summary (`COMPOSITION.health_summary.v1`)

Profile: http://hl7.org/fhir/uv/ips/StructureDefinition/Composition-uv-ips (2.0.0)

## Covered sections

| IPS section                | LOINC   | openEHR                                                                           | Status                                                                                        |
|----------------------------|---------|-----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| Problem List               | 11450-4 | `SECTION.adhoc.v1_problem_list` -> `EVALUATION.problem_diagnosis.v1`              | mapped                                                                                        |
| Allergies and Intolerances | 48765-2 | `SECTION.adhoc.v1_adverse_reaction_list` -> `EVALUATION.adverse_reaction_risk.v2` | mapped                                                                                        |
| Medical Devices            | 46264-8 | `SECTION.adhoc.v1_medical_devices` -> `EVALUATION.device_summary.v0`              | mapped                                                                                        |
| Medication List            | 10160-0 | `SECTION.adhoc.v1_medication_list`                                                | section header, `emptyReason` and narrative only - the `entry` mapping is not implemented yet |
| History of Procedures      | 47519-4 | `SECTION.adhoc.v1` (`IPS History of Procedures`) -> `ACTION.procedure.v1`         | mapped                                                                                        |

## Extensions

Archetypes shared with other projects keep their vanilla model under `model/` and IPS-specific behaviour lives in an
extension here, the same way KDS does it:

- `IPS_problem_diagnose` extends `EVALUATION.problem_diagnosis.v1` - adds abatement date, diagnostic certainty, stage,
  evidence and the problem qualifier slot.
- `IPS_problem_qualifier` extends `CLUSTER.problem_qualifier.v2` - adds `Condition.clinicalStatus`
  (active/inactive, resolution, remission and occurrence phase). The vanilla model already covers
  `Condition.verificationStatus`, so these mappings are purely additive.
- `IPS_adverse_reaction` extends `EVALUATION.adverse_reaction_risk.v2` - adds the abatement date.
- `IPS_procedure` extends `ACTION.procedure.v1` - adds the template's careflow steps and the indication
  (`Procedure.reasonCode`), writes on-hold as the template's `current_state` 527, and takes `performed` from the
  ACTION's own `time` instead of the IPS composition's context times (a `performedPeriod` start goes to Start
  datetime, `at0073`). `Procedure.performer` is read from the ACTION's other participations and not written to
  openEHR, so it never becomes a participation or the provider of the whole IPS composition.

## Origin of the History of Procedures section

The History of Procedures section comes from the EPS mappings of the Nordic openEHR hackathon. They were reworked
into this project's structure: a sub-context plus extensions of the vanilla models, without ConceptMaps, and limited
to the nodes the IPS templates have.
