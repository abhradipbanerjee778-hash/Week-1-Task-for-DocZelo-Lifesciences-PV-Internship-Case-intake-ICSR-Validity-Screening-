# DocZelo Life Sciences — Pharmacovigilance Internship
## Week 01 | Adverse Event (AE) Intake & Case Validity Screening

**Task:** Task 01  
**Dataset:** 8 synthetic training scenarios  
**Deliverables:** Excel Case Intake Log, Case Summary Report, and this README.

> **Training-data disclaimer:** All eight cases are fictional and created solely for this learning exercise. They are not real patient reports, are not extracted from medical records, and must not be submitted to a regulator or represented as real-world safety data.

## 1. Objective

Practise pharmacovigilance intake by identifying whether sample patient/reporter scenarios meet the four minimum ICSR validity criteria, classifying cases as serious or non-serious, recording missing information, and drafting targeted follow-up questions in a structured case log.

## 2. Week-1 submission SOP / workflow

1. **Review the scenario:** identify the patient, reporter, suspected medicinal product, adverse event, clinical course, and available source.
2. **Screen ICSR validity:** check all four minimum criteria:
   - Identifiable patient
   - Identifiable reporter
   - Suspect medicinal product
   - Adverse event/reaction
3. **Assign validity:** mark `VALID` only if all four elements are present. Mark `INVALID` if one or more are absent and document the missing element(s).
4. **Assess seriousness separately:** determine whether the event resulted in death, was life-threatening, required or prolonged inpatient hospitalisation, caused persistent/significant disability or incapacity, caused a congenital anomaly/birth defect, or was otherwise medically important.
5. **Record the rationale:** document why the case is serious or non-serious based on the scenario. Do not equate symptom intensity with regulatory seriousness.
6. **Document gaps and follow-up:** write focused questions to obtain missing minimum criteria first, then clinically relevant details such as dates, dose, treatment, concomitant medicines, investigations, and outcome.
7. **Quality check:** verify case counts and ensure that the Excel log and summary report agree.

## 3. Deliverables

| File | Description |
|---|---|
| `Week1_Case_Intake_Log.xlsx` | Structured case log, validity criteria, seriousness rationale, missing fields, follow-up questions, source, and a criteria guide/dashboard. |
| `Week1_Case_Summary_Report.docx` | Case-by-case screening brief, findings, results, limitations, and conclusion. |
| `README.md` | Task objective, SOP, findings, results, and repository guide. |

## 4. Findings

- Total cases screened: **8**
- Valid ICSR cases: **6**
- Invalid ICSR cases: **2**
- Serious cases: **5**
- Non-serious cases: **3**
- Valid serious cases: **4**
- Valid non-serious cases: **2**
- Invalid serious cases: **1**
- Invalid non-serious cases: **1**

### Invalid cases requiring follow-up

- **DZ-W1-002:** identifiable patient and identifiable reporter are both missing. Obtain a meaningful patient descriptor and the reporter's identity/role plus a reliable contact route.
- **DZ-W1-008:** identifiable reporter is missing. Identify who supplied the narrative and obtain a contact route. Clarify clinical course and whether hospitalisation or another seriousness criterion occurred.

## 5. Result

Six of eight synthetic scenarios met all four minimum ICSR validity criteria (75% validity rate). Five cases were classified as serious and three as non-serious. The two invalid cases comprise one serious case (DZ-W1-008, inpatient cardiac monitoring reported) and one non-serious case (DZ-W1-002). Validity and seriousness are separate assessments: seriousness does not compensate for a missing minimum validity element.

## 6. Repository structure

```text
DocZelo_Week1_PV_Submission/
├── README.md
├── Week1_Case_Intake_Log.xlsx
└── Week1_Case_Summary_Report.docx
```

## 7. Important definitions and limitations

**Minimum ICSR validity criteria:** identifiable patient, identifiable reporter, suspect medicinal product, and adverse event/reaction.

**Seriousness criteria:** death; life-threatening event; inpatient hospitalisation or prolongation of existing hospitalisation; persistent/significant disability or incapacity; congenital anomaly/birth defect; or other medically important event.

**Seriousness is not the same as severity.** A symptom described as intense is not automatically a serious adverse event unless a seriousness criterion is met.

The seriousness assessment is an educational classification based only on the short synthetic narratives. DZ-W1-005 requires confirmation that the event was assessed as life-threatening. DZ-W1-008 is classified as serious because inpatient cardiac monitoring is reported; its reporter remains unidentified and must be followed up. In real case processing, follow the organisation's current SOP, applicable regulatory requirements, and medical review process.

## 8. Reference framework

- ICH E2A — *Clinical Safety Data Management: Definitions and Standards for Expedited Reporting*.
- ICH E2D — *Post-Approval Safety Data Management: Definitions and Standards for Expedited Reporting*.
- DocZelo Life Sciences — Week 01 roadmap supplied for this task.

This repository is an educational portfolio exercise and not a validated pharmacovigilance database or regulatory submission.
