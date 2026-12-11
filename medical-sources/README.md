# POM medical sources

Every question POM's **Ask your doctor** feature can show, when it is asked, and the published guideline,
study or reference behind it, with the exact claim POM takes from each source.

- POM prepares questions to bring to a clinician. It never recommends a test, treatment, medication or dose.
- Questions come from a fixed, reviewed rules table. No AI writes or rewords them.
- A source not re-reviewed within 365 days is withheld in the app until it is.
- New publications are checked monthly; changes are made only after review.

Rules version **2026.11.05.5** · 34 questions · 33 sources · machine-readable: [sources.json](sources.json)

_Not medical advice. Discuss any result with your clinician._

## Cholesterol

### My LDL-C was [your result], at or above 190 mg/dL. Should we check for secondary causes or familial hypercholesterolemia, and does this need a specialist?

- **Asked when:** LDL-C is 190 mg/dL (4.9 mmol/L) or higher.
- **Rule:** `lipids.ldl.190`
- **Why:** Treats LDL-C of 190 mg/dL or higher as severe hypercholesterolemia, with evaluation for secondary causes and familial hypercholesterolemia. — [Blumenthal RS, Morris PB, Gaudino M, et al. 2026 ACC/AHA/AACVPR/ABC/ACPM/ADA/AGS/APhA/ASPC/NLA/PCNA Guideline on the Management of Dyslipidemia. Circulation. 2026. doi:10.1161/CIR.0000000000001423](https://doi.org/10.1161/CIR.0000000000001423)

### My LDL-C was [your result]. Is it persistently 160 mg/dL or higher, and should we recheck it to confirm?

- **Asked when:** LDL-C is 160–189 mg/dL (4.1–4.9 mmol/L).
- **Rule:** `lipids.ldl.160.persistent`
- **Why:** Lists persistently elevated LDL-C of 160 mg/dL or higher as a risk-enhancing factor; one result does not show persistence. — [Blumenthal RS, Morris PB, Gaudino M, et al. 2026 ACC/AHA/AACVPR/ABC/ACPM/ADA/AGS/APhA/ASPC/NLA/PCNA Guideline on the Management of Dyslipidemia. Circulation. 2026. doi:10.1161/CIR.0000000000001423](https://doi.org/10.1161/CIR.0000000000001423)

### My non-HDL cholesterol was [your result]. Should non-HDL be one of the goals we track alongside LDL?

- **Asked when:** Non-HDL cholesterol is flagged by the lab.
- **Rule:** `lipids.non_hdl.goal`
- **Why:** Sets treatment goals for both LDL-C and non-HDL-C, with lower goals for higher-risk groups. — [Blumenthal RS, Morris PB, Gaudino M, et al. 2026 ACC/AHA/AACVPR/ABC/ACPM/ADA/AGS/APhA/ASPC/NLA/PCNA Guideline on the Management of Dyslipidemia. Circulation. 2026. doi:10.1161/CIR.0000000000001423](https://doi.org/10.1161/CIR.0000000000001423)

### My triglycerides were [your result], at or above 500 mg/dL. Does this need prompt follow-up, and was it a fasting sample?

- **Asked when:** Triglycerides are 500 mg/dL (5.6 mmol/L) or higher.
- **Rule:** `lipids.tg.500`
- **Why:** Treats fasting triglycerides of 500 mg/dL or higher as a marked elevation that needs evaluation. — [Blumenthal RS, Morris PB, Gaudino M, et al. 2026 ACC/AHA/AACVPR/ABC/ACPM/ADA/AGS/APhA/ASPC/NLA/PCNA Guideline on the Management of Dyslipidemia. Circulation. 2026. doi:10.1161/CIR.0000000000001423](https://doi.org/10.1161/CIR.0000000000001423)

### My triglycerides were [your result]. Was this a fasting sample, and should it be repeated fasting to confirm?

- **Asked when:** Triglycerides are 150–499 mg/dL (1.7–5.6 mmol/L).
- **Rule:** `lipids.tg.fasting`
- **Why:** Lists persistently elevated fasting triglycerides of 150 mg/dL or higher as a risk-enhancing factor; non-fasting results are interpreted differently. — [Blumenthal RS, Morris PB, Gaudino M, et al. 2026 ACC/AHA/AACVPR/ABC/ACPM/ADA/AGS/APhA/ASPC/NLA/PCNA Guideline on the Management of Dyslipidemia. Circulation. 2026. doi:10.1161/CIR.0000000000001423](https://doi.org/10.1161/CIR.0000000000001423)

### Can we estimate my 10-year cardiovascular risk (for example with the PREVENT calculator) using my cholesterol, HDL, blood pressure and other factors, and what does it mean for next steps?

- **Asked when:** Any cholesterol result is flagged (asked once per panel).
- **Rule:** `lipids.panel.risk_estimate`
- **Why:** Uses estimated 10-year risk (PREVENT) to place adults in risk groups such as borderline or intermediate, which guide next steps. — [Blumenthal RS, Morris PB, Gaudino M, et al. 2026 ACC/AHA/AACVPR/ABC/ACPM/ADA/AGS/APhA/ASPC/NLA/PCNA Guideline on the Management of Dyslipidemia. Circulation. 2026. doi:10.1161/CIR.0000000000001423](https://doi.org/10.1161/CIR.0000000000001423)
- **Why:** PREVENT estimates 10-year cardiovascular risk from factors including cholesterol, HDL cholesterol, blood pressure, diabetes, smoking and kidney function. — [Khan SS, Matsushita K, Sang Y, et al. Development and validation of the American Heart Association's PREVENT equations. Circulation. 2024;149:430-449. doi:10.1161/CIRCULATIONAHA.123.067626](https://doi.org/10.1161/CIRCULATIONAHA.123.067626)

### I have no Lp(a) result on record. Should I have Lp(a) measured once?

- **Asked when:** Any cholesterol result is flagged and no Lp(a) result is on record.
- **Rule:** `lipids.lpa.once`
- **Why:** Recommends measuring Lp(a) at least once in adulthood (Class 1). — [Blumenthal RS, Morris PB, Gaudino M, et al. 2026 ACC/AHA/AACVPR/ABC/ACPM/ADA/AGS/APhA/ASPC/NLA/PCNA Guideline on the Management of Dyslipidemia. Circulation. 2026. doi:10.1161/CIR.0000000000001423](https://doi.org/10.1161/CIR.0000000000001423)
- **Why:** Recommends that every adult has Lp(a) measured at least once. — [Kronenberg F, Mora S, Stroes ESG, et al. Lipoprotein(a) in atherosclerotic cardiovascular disease and aortic stenosis: a European Atherosclerosis Society consensus statement. Eur Heart J. 2022. doi:10.1093/eurheartj/ehac361](https://doi.org/10.1093/eurheartj/ehac361)

### Would an ApoB test add useful information alongside my cholesterol results?

- **Asked when:** Any cholesterol result is flagged and no ApoB result is on record.
- **Rule:** `lipids.apob`
- **Why:** Supports selective ApoB measurement to assess residual risk, for example with high triglycerides, metabolic syndrome or diabetes. — [Blumenthal RS, Morris PB, Gaudino M, et al. 2026 ACC/AHA/AACVPR/ABC/ACPM/ADA/AGS/APhA/ASPC/NLA/PCNA Guideline on the Management of Dyslipidemia. Circulation. 2026. doi:10.1161/CIR.0000000000001423](https://doi.org/10.1161/CIR.0000000000001423)
- **Why:** Reviews evidence that ApoB, a count of atherogenic particles, can capture risk that LDL-C alone misses. — [Sniderman AD, Thanassoulis G, Glavinovic T, et al. Apolipoprotein B particles and cardiovascular disease: a narrative review. JAMA Cardiol. 2019;4(12):1287-1295. doi:10.1001/jamacardio.2019.3780](https://doi.org/10.1001/jamacardio.2019.3780)

### If my 10-year cardiovascular risk is borderline or intermediate, would a coronary artery calcium (CAC) scan help us decide next steps?

- **Asked when:** Any cholesterol result is flagged, age 40–75 at the test, and no previous calcium scan.
- **Rule:** `lipids.cac`
- **Why:** Supports considering CAC scoring to reclassify risk in adults at borderline or intermediate risk when the decision is uncertain. — [Blumenthal RS, Morris PB, Gaudino M, et al. 2026 ACC/AHA/AACVPR/ABC/ACPM/ADA/AGS/APhA/ASPC/NLA/PCNA Guideline on the Management of Dyslipidemia. Circulation. 2026. doi:10.1161/CIR.0000000000001423](https://doi.org/10.1161/CIR.0000000000001423)
- **Why:** In MESA, CAC was strongly and gradedly associated with 10-year ASCVD events, independent of standard risk factors. — [Budoff MJ, Young R, Burke G, et al. Ten-year association of coronary artery calcium with atherosclerotic cardiovascular disease (ASCVD) events: the Multi-Ethnic Study of Atherosclerosis (MESA). Eur Heart J. 2018;39(25):2401-2408. doi:10.1093/eurheartj/ehy217](https://doi.org/10.1093/eurheartj/ehy217)

## Blood sugar

### My A1c was [your result], in the range the ADA uses for diabetes. Should it be confirmed with a repeat test?

- **Asked when:** A1c is 6.5% (48 mmol/mol) or higher.
- **Rule:** `glucose.a1c.diabetes`
- **Why:** Treats an A1C of 6.5% or higher as meeting a diabetes criterion; without clear symptoms it usually needs confirming with a second test. — [American Diabetes Association Professional Practice Committee. 2. Diagnosis and Classification of Diabetes: Standards of Care in Diabetes—2026. Diabetes Care. 2026;49(Suppl 1):S27. doi:10.2337/dc26-S002](https://doi.org/10.2337/dc26-s002)

### My A1c was [your result], in the range the ADA calls prediabetes. Should we recheck it, and how often should I be tested?

- **Asked when:** A1c is 5.7–6.4% (39–47 mmol/mol).
- **Rule:** `glucose.a1c.prediabetes`
- **Why:** Treats an A1C of 5.7–6.4% as the prediabetes range; one result is not a diagnosis. — [American Diabetes Association Professional Practice Committee. 2. Diagnosis and Classification of Diabetes: Standards of Care in Diabetes—2026. Diabetes Care. 2026;49(Suppl 1):S27. doi:10.2337/dc26-S002](https://doi.org/10.2337/dc26-s002)
- **Why:** Recommends screening adults 35 to 70 with overweight or obesity, and suggests every 3 years may be reasonable when results are normal. — [US Preventive Services Task Force. Screening for Prediabetes and Type 2 Diabetes: US Preventive Services Task Force Recommendation Statement. JAMA. 2021. doi:10.1001/jama.2021.12531](https://www.uspreventiveservicestaskforce.org/uspstf/recommendation/screening-for-prediabetes-and-type-2-diabetes)

### My fasting glucose was [your result], in the range the ADA uses for diabetes. Should it be confirmed with a repeat test?

- **Asked when:** Glucose is 126 mg/dL (7.0 mmol/L) or higher and the sample is documented as fasting.
- **Rule:** `glucose.fasting.diabetes`
- **Why:** Uses fasting plasma glucose of 126 mg/dL or higher, after at least 8 hours without calories, as a diabetes criterion that usually needs confirming. — [American Diabetes Association Professional Practice Committee. 2. Diagnosis and Classification of Diabetes: Standards of Care in Diabetes—2026. Diabetes Care. 2026;49(Suppl 1):S27. doi:10.2337/dc26-S002](https://doi.org/10.2337/dc26-s002)

### My fasting glucose was [your result], in the range the ADA calls prediabetes. Should we recheck it?

- **Asked when:** Glucose is 100–125 mg/dL (5.6–6.9 mmol/L) and the sample is documented as fasting.
- **Rule:** `glucose.fasting.prediabetes`
- **Why:** Uses fasting plasma glucose of 100–125 mg/dL, after at least 8 hours without calories, as the prediabetes range. — [American Diabetes Association Professional Practice Committee. 2. Diagnosis and Classification of Diabetes: Standards of Care in Diabetes—2026. Diabetes Care. 2026;49(Suppl 1):S27. doi:10.2337/dc26-S002](https://doi.org/10.2337/dc26-s002)

### My glucose was [your result]. Was this a fasting sample? If not, should it be repeated fasting, or checked with an A1c?

- **Asked when:** Glucose is flagged and fasting is not documented.
- **Rule:** `glucose.fasting.unknown`
- **Why:** Applies its fasting glucose thresholds only after at least 8 hours without calories; other glucose tests are interpreted differently. — [American Diabetes Association Professional Practice Committee. 2. Diagnosis and Classification of Diabetes: Standards of Care in Diabetes—2026. Diabetes Care. 2026;49(Suppl 1):S27. doi:10.2337/dc26-S002](https://doi.org/10.2337/dc26-s002)

### Would a structured lifestyle program, such as a Diabetes Prevention Program, be right for me?

- **Asked when:** A1c or fasting glucose is in the prediabetes range (asked once).
- **Rule:** `glucose.panel.prevention`
- **Why:** Says people with prediabetes should be offered or referred to effective preventive interventions, such as lifestyle programs focused on diet and physical activity. — [US Preventive Services Task Force. Screening for Prediabetes and Type 2 Diabetes: US Preventive Services Task Force Recommendation Statement. JAMA. 2021. doi:10.1001/jama.2021.12531](https://www.uspreventiveservicestaskforce.org/uspstf/recommendation/screening-for-prediabetes-and-type-2-diabetes)
- **Why:** In adults at high risk, a structured lifestyle program reduced new cases of type 2 diabetes by 58% compared with placebo. — [Diabetes Prevention Program Research Group. Reduction in the incidence of type 2 diabetes with lifestyle intervention or metformin. N Engl J Med. 2002;346(6):393-403. doi:10.1056/NEJMoa012512](https://doi.org/10.1056/NEJMoa012512)

### Could anything make my A1c less accurate for me, such as low iron (even without anemia), anemia, recent blood loss or a hemoglobin variant?

- **Asked when:** A1c is flagged (asked once).
- **Rule:** `glucose.panel.a1c_accuracy`
- **Why:** Notes that A1C may be unreliable with some hemoglobin variants, altered red-cell turnover (for example anemia or blood loss) or certain therapies. — [American Diabetes Association Professional Practice Committee. 2. Diagnosis and Classification of Diabetes: Standards of Care in Diabetes—2026. Diabetes Care. 2026;49(Suppl 1):S27. doi:10.2337/dc26-S002](https://doi.org/10.2337/dc26-s002)
- **Why:** Iron deficiency anemia falsely raises HbA1c, and iron deficiency without anemia may also raise it, likely because red blood cells live longer when iron is low. (Abstract, Conclusions; full text, Discussion) — [Interference of iron deficiency in glycated hemoglobin testing and its clinical implications: a systematic review and meta-analysis. Biochem Med (Zagreb). 2026. doi:10.11613/BM.2026.030503](https://doi.org/10.11613/BM.2026.030503)

## Kidney

### Should my kidney tests be repeated to see whether this lasts 3 months or more, rather than reading one result?

- **Asked when:** Any kidney result is flagged (asked once; names an eGFR below 60).
- **Rule:** `kidney.panel.confirm`
- **Why:** Advises repeating tests after an unexpected abnormal result and not assuming kidney disease from a single eGFR or albumin value; chronic kidney disease needs at least 3 months, and an eGFR below 60 is flagged as low. — [Kidney Disease: Improving Global Outcomes (KDIGO) CKD Work Group. KDIGO 2024 Clinical Practice Guideline for the Evaluation and Management of Chronic Kidney Disease. Kidney Int. 2024;105(4S):S117-S314.](https://kdigo.org/wp-content/uploads/2026/05/KDIGO-2024-CKD-Guideline-Summary-Recommendations-and-Practice-Points.pdf)

### Should I have a urine albumin-to-creatinine ratio (uACR) test along with my eGFR?

- **Asked when:** Any kidney result is flagged and no urine albumin (uACR) is on record.
- **Rule:** `kidney.panel.uacr`
- **Why:** Recommends testing both urine albumin and estimated GFR in people at risk for, or with, chronic kidney disease. — [Kidney Disease: Improving Global Outcomes (KDIGO) CKD Work Group. KDIGO 2024 Clinical Practice Guideline for the Evaluation and Management of Chronic Kidney Disease. Kidney Int. 2024;105(4S):S117-S314.](https://kdigo.org/wp-content/uploads/2026/05/KDIGO-2024-CKD-Guideline-Summary-Recommendations-and-Practice-Points.pdf)

### Could my muscle mass, diet or recent hard training have affected my creatinine-based eGFR, and would a cystatin C test give a more accurate estimate?

- **Asked when:** Creatinine or eGFR is flagged and no cystatin C is on record.
- **Rule:** `kidney.panel.cystatin`
- **Why:** Notes creatinine is affected by muscle mass, exercise and diet, and recommends adding cystatin C (eGFRcr-cys) when the creatinine estimate is less accurate and the result matters for decisions. — [Kidney Disease: Improving Global Outcomes (KDIGO) CKD Work Group. KDIGO 2024 Clinical Practice Guideline for the Evaluation and Management of Chronic Kidney Disease. Kidney Int. 2024;105(4S):S117-S314.](https://kdigo.org/wp-content/uploads/2026/05/KDIGO-2024-CKD-Guideline-Summary-Recommendations-and-Practice-Points.pdf)

## Liver

### Should my liver tests be repeated to confirm, and if they stay raised, what evaluation makes sense?

- **Asked when:** ALT, AST or alkaline phosphatase is flagged (asked once).
- **Rule:** `liver.panel.repeat`
- **Why:** Recommends repeating the liver panel or doing a clarifying test to confirm an abnormal result before further evaluation. — [Kwo PY, Cohen SM, Lim JK. ACG Clinical Guideline: Evaluation of Abnormal Liver Chemistries. Am J Gastroenterol. 2017. doi:10.1038/ajg.2016.517](https://doi.org/10.1038/ajg.2016.517)

### I train regularly. Could hard exercise in the days before the test have raised my AST or ALT, and should we repeat after a few lighter days or check creatine kinase (CK)?

- **Asked when:** ALT or AST is flagged (asked once).
- **Rule:** `liver.panel.exercise`
- **Why:** After one hour of weightlifting, AST and ALT rose significantly in healthy men and stayed raised for at least 7 days. — [Pettersson J, Hindorf U, Persson P, et al. Muscular exercise can cause highly pathological liver function tests in healthy men. Br J Clin Pharmacol. 2008;65(2):253-259. doi:10.1111/j.1365-2125.2007.03001.x](https://doi.org/10.1111/j.1365-2125.2007.03001.x)
- **Why:** Lists strenuous exercise and muscle injury as non-liver causes of raised AST/ALT, with creatine kinase as the first check for a muscle source. — [Kwo PY, Cohen SM, Lim JK. ACG Clinical Guideline: Evaluation of Abnormal Liver Chemistries. Am J Gastroenterol. 2017. doi:10.1038/ajg.2016.517](https://doi.org/10.1038/ajg.2016.517)

### Should a FIB-4 score be calculated to check my risk of liver scarring, for example from fatty liver?

- **Asked when:** ALT or AST is flagged (asked once).
- **Rule:** `liver.panel.fib4`
- **Why:** Recommends a first risk assessment with the FIB-4 score for people with suspected fatty liver or metabolic risk factors; FIB-4 below 1.3 indicates low risk. — [Rinella ME, Neuschwander-Tetri BA, Siddiqui MS, et al. AASLD Practice Guidance on the clinical assessment and management of nonalcoholic fatty liver disease. Hepatology. 2023. doi:10.1097/HEP.0000000000000323](https://doi.org/10.1097/HEP.0000000000000323)

### My alkaline phosphatase was [your result]. Should a GGT test check whether it comes from the liver or from bone?

- **Asked when:** Alkaline phosphatase is high and no GGT is on record.
- **Rule:** `liver.alp.ggt`
- **Why:** Recommends confirming a raised alkaline phosphatase with GGT (or ALP fractionation) to show whether it comes from the liver. — [Kwo PY, Cohen SM, Lim JK. ACG Clinical Guideline: Evaluation of Abnormal Liver Chemistries. Am J Gastroenterol. 2017. doi:10.1038/ajg.2016.517](https://doi.org/10.1038/ajg.2016.517)

### My bilirubin was [your result]. Should it be split into direct and indirect bilirubin? If only indirect is mildly raised and my other liver tests are normal, could it be Gilbert syndrome?

- **Asked when:** Bilirubin is high.
- **Rule:** `liver.bilirubin.fractionate`
- **Why:** Recommends fractionating raised total bilirubin, and says mild unconjugated bilirubin with normal liver enzymes in a healthy person usually suggests Gilbert syndrome. — [Kwo PY, Cohen SM, Lim JK. ACG Clinical Guideline: Evaluation of Abnormal Liver Chemistries. Am J Gastroenterol. 2017. doi:10.1038/ajg.2016.517](https://doi.org/10.1038/ajg.2016.517)

## Blood count and iron

### I do endurance training. Could extra plasma volume from training ("sports anemia") explain part of my lower hemoglobin or hematocrit, and what would rule out a real anemia?

- **Asked when:** Hemoglobin or hematocrit is low (asked once).
- **Rule:** `cbc.panel.training`
- **Why:** Endurance-trained athletes often have a slightly lower hematocrit ("sports anemia") because training expands plasma volume, while their total red-cell mass is higher. — [Mairbäurl H. Red blood cells in sports: effects of exercise and training on oxygen supply by red blood cells. Front Physiol. 2013;4:332. doi:10.3389/fphys.2013.00332](https://doi.org/10.3389/fphys.2013.00332)

### Should iron studies, including ferritin, be checked?

- **Asked when:** Hemoglobin or hematocrit is low and no ferritin is on record.
- **Rule:** `cbc.panel.iron_studies`
- **Why:** Recommends defining iron deficiency by a ferritin below 45 ng/mL (rather than 15 ng/mL) in people with anemia. — [Ko CW, Siddique SM, Patel A, et al. AGA Clinical Practice Guidelines on the Gastrointestinal Evaluation of Iron Deficiency Anemia. Gastroenterology. 2020. doi:10.1053/j.gastro.2020.06.046](https://doi.org/10.1053/j.gastro.2020.06.046)

### My ferritin was [your result]. Does this suggest low iron stores, and should we look for a cause?

- **Asked when:** Ferritin is low or below 45 ng/mL.
- **Rule:** `iron.ferritin.low`
- **Why:** Recommends defining iron deficiency by a ferritin below 45 ng/mL (rather than 15 ng/mL) in people with anemia. — [Ko CW, Siddique SM, Patel A, et al. AGA Clinical Practice Guidelines on the Gastrointestinal Evaluation of Iron Deficiency Anemia. Gastroenterology. 2020. doi:10.1053/j.gastro.2020.06.046](https://doi.org/10.1053/j.gastro.2020.06.046)

## Electrolytes

### My potassium was [your result]. Could the blood draw itself (fist clenching, a tight tourniquet or a delayed sample) have raised it, and should it be repeated?

- **Asked when:** Potassium is high.
- **Rule:** `lytes.potassium.high`
- **Why:** Reviews how potassium results can be falsely raised before analysis: high platelet, white-cell or red-cell counts, the sample type, the blood-collection procedure (including patient preparation and contamination), and tube transport and storage; hemolysis is one of the most frequent causes. (Abstract) — [Erroneous potassium results: preanalytical causes, detection, and corrective actions. Crit Rev Clin Lab Sci. 2023. doi:10.1080/10408363.2023.2195936](https://doi.org/10.1080/10408363.2023.2195936)
- **Why:** Explains that blood-draw factors such as hemolysis, fist clenching, a prolonged tourniquet, delayed processing or very high platelet or white cell counts can falsely raise potassium. — [Acute Care Testing (Radiometer). Pseudohyperkalemia (review, citing Don BR et al., N Engl J Med 1990;322:1290-1292).](https://acutecaretesting.org/en/articles/pseudohyperkalemia)

### My sodium was [your result]. Could drinking more fluid than I lost around long training sessions have lowered it, and should it be rechecked?

- **Asked when:** Sodium is low.
- **Rule:** `lytes.sodium.low`
- **Why:** Defines exercise-associated hyponatremia as low sodium during or up to 24 hours after activity, mainly from drinking more fluid than is lost. — [Hew-Butler T, Rosner MH, Fowkes-Godek S, et al. Statement of the 3rd International Exercise-Associated Hyponatremia Consensus Development Conference, Carlsbad, California, 2015. Br J Sports Med. 2015;49(22):1432.](https://bjsm.bmj.com/content/49/22/1432)

## Thyroid

### My TSH was [your result]. Should it be repeated in about 3 months with a free T4 (not during an illness, and in the same fasting state as this test)? Would a one-time thyroid antibody (TPO) test help, and could any biotin supplements have affected the result?

- **Asked when:** TSH is high.
- **Rule:** `thyroid.tsh.high`
- **Why:** Advises not testing thyroid function during an acute illness (1.2.6), measuring FT4 when TSH is above the reference range (1.2.8), asking about biotin supplements because they can make results falsely high or low (1.2.11), considering a one-time TPO antibody test (1.5.1), and basing decisions on TSH on 2 occasions 3 months apart (1.5.3–1.5.4). (Recommendations 1.2.6, 1.2.8, 1.2.11, 1.5.1, 1.5.3–1.5.4) — [National Institute for Health and Care Excellence. Thyroid disease: assessment and management. NICE guideline NG145 (2019, updated 2023). Recommendations 1.2.6, 1.2.8, 1.2.11, 1.5.1, 1.5.3–1.5.4.](https://www.nice.org.uk/guidance/ng145/chapter/Recommendations)
- **Why:** Across 14 studies, TSH measured after eating was lower than fasting TSH (by about 0.8 mIU/L on average, low-certainty evidence), while free T4 did not differ; the authors suggest standardising and recording fasting status when interpreting borderline results. (Abstract, Conclusion) — [Effect of fasting and postprandial states on thyroid function test parameters and diagnostic interpretation: a systematic review and meta-analysis. Endocrine. 2026;91(1):351. doi:10.1007/s12020-026-04834-x](https://doi.org/10.1007/s12020-026-04834-x)

## Vitamin D

### My vitamin D was [your result]. Does this result need follow-up or retesting for me, given that routine testing isn't advised for most healthy adults?

- **Asked when:** Vitamin D is flagged.
- **Rule:** `vitd.followup`
- **Why:** Suggests against routine vitamin D (25(OH)D) testing in healthy adults, and notes that levels giving specific health benefits have not been established in trials. — [Demay MB, Pittas AG, Bikle DD, et al. Vitamin D for the Prevention of Disease: An Endocrine Society Clinical Practice Guideline. J Clin Endocrinol Metab. 2024. doi:10.1210/clinem/dgae290](https://doi.org/10.1210/clinem/dgae290)

## Any flagged result

### Could something temporary explain my [test name] result of [your result], such as what I ate or drank, a medicine or supplement, or hard exercise before the test?

- **Asked when:** Any flagged result with no reviewed specific questions.
- **Rule:** `general.explain`
- **Why:** Lists foods and drinks, medicines or supplements, and hard exercise before a test among the things that can affect results. — [MedlinePlus, U.S. National Library of Medicine. How to Understand Your Lab Results.](https://medlineplus.gov/lab-tests/how-to-understand-your-lab-results/)

### Should this test be repeated to confirm the result, and if so when?

- **Asked when:** Any flagged result with no reviewed specific questions.
- **Rule:** `general.repeat`
- **Why:** Says a result that may be inaccurate or is uncertain is often tested again. — [MedlinePlus, U.S. National Library of Medicine. How to Understand Your Lab Results.](https://medlineplus.gov/lab-tests/how-to-understand-your-lab-results/)
- **Why:** Reference intervals cover the central 95% of healthy people, so about 5% of healthy results fall outside them and are flagged. — [Ozarda Y. Reference intervals: current status, recent developments and future considerations. Biochem Med (Zagreb). 2016;26(1):5-11. doi:10.11613/BM.2016.001](https://doi.org/10.11613/BM.2016.001)

### My previous [test name] was [your result] on [earlier date]. Is the change meaningful, and were both tests from the same lab?

- **Asked when:** Any flagged result with no reviewed specific questions and an earlier result on record.
- **Rule:** `general.trend`
- **Why:** Advises using the same lab when looking at trends, because results from different labs can't be directly compared. — [MedlinePlus, U.S. National Library of Medicine. How to Understand Your Lab Results.](https://medlineplus.gov/lab-tests/how-to-understand-your-lab-results/)

## Before a blood test

Shown once you set a blood test date. The fasting item appears only if you say you were asked to fast.

- **Keep training easy for the 3 days before, and skip heavy or new strength work in the week before.** Hard exercise before a test can affect results; one hour of weightlifting kept AST and ALT raised for at least 7 days in healthy men. — [Pettersson J, Hindorf U, Persson P, et al. Muscular exercise can cause highly pathological liver function tests in healthy men. Br J Clin Pharmacol. 2008;65(2):253-259. doi:10.1111/j.1365-2125.2007.03001.x](https://doi.org/10.1111/j.1365-2125.2007.03001.x); [MedlinePlus, U.S. National Library of Medicine. How to Understand Your Lab Results.](https://medlineplus.gov/lab-tests/how-to-understand-your-lab-results/)
- **You were asked to fast: nothing but water for at least 8 hours before the draw.** Fasting glucose thresholds apply after at least 8 hours without calories. — [American Diabetes Association Professional Practice Committee. 2. Diagnosis and Classification of Diabetes: Standards of Care in Diabetes—2026. Diabetes Care. 2026;49(Suppl 1):S27. doi:10.2337/dc26-S002](https://doi.org/10.2337/dc26-s002)
- **Ask your doctor or lab whether any medicine or supplement should be paused before the test.** Medicines and supplements are among the things that can affect results. — [MedlinePlus, U.S. National Library of Medicine. How to Understand Your Lab Results.](https://medlineplus.gov/lab-tests/how-to-understand-your-lab-results/)
- **During the draw, keep your hand relaxed: don't pump or clench your fist.** Fist clenching, a long tourniquet or a delayed sample can falsely raise potassium. — [Acute Care Testing (Radiometer). Pseudohyperkalemia (review, citing Don BR et al., N Engl J Med 1990;322:1290-1292).](https://acutecaretesting.org/en/articles/pseudohyperkalemia)
- **If you can, use the same lab as last time so your trends compare fairly.** Results from different labs can't be directly compared when looking at trends. — [MedlinePlus, U.S. National Library of Medicine. How to Understand Your Lab Results.](https://medlineplus.gov/lab-tests/how-to-understand-your-lab-results/)

## Scores POM calculates

Shown with the formula, every input and the source; context for your clinician, not a diagnosis, and not clinician-reviewed.

### FIB-4 score

- **Shown when:** A liver result (AST or ALT) is flagged and AST, ALT and platelets come from the same blood draw.
- **Formula:** FIB-4 = (age × AST) ÷ (platelets × √ALT)
- **Reading:** Below 1.3 is described as low risk of advanced fibrosis (AASLD 2023).
- **Source:** Defines FIB-4 as (age × AST) / (platelets × √ALT), with age in years, AST and ALT in U/L and platelets in 10⁹/L. — [Sterling RK, Lissen E, Clumeck N, et al. Development of a simple noninvasive index to predict significant fibrosis in patients with HIV/HCV coinfection. Hepatology. 2006;43(6):1317-1325. doi:10.1002/hep.21178](https://doi.org/10.1002/hep.21178)
- **Source:** Recommends a first risk assessment with FIB-4; FIB-4 below 1.3 indicates low risk of advanced fibrosis. — [Rinella ME, Neuschwander-Tetri BA, Siddiqui MS, et al. AASLD Practice Guidance on the clinical assessment and management of nonalcoholic fatty liver disease. Hepatology. 2023. doi:10.1097/HEP.0000000000000323](https://doi.org/10.1097/HEP.0000000000000323)

### 10-year cardiovascular risk (PREVENT)

- **Shown when:** A cholesterol result is flagged and age 30–79, sex, total cholesterol, HDL, eGFR, systolic blood pressure (Apple Health or entered) and the yes/no questions are all known.
- **Formula:** PREVENT base 10-year equations for total CVD and ASCVD (Khan 2024), coefficients from preventr
- **Reading:** Shown against the 2026 ACC/AHA PREVENT-ASCVD categories: <3%, 3% to <5% borderline, 5% to <10% intermediate, ≥10%.
- **Source:** PREVENT estimates 10-year cardiovascular risk for adults aged 30–79 from age, sex, cholesterol, HDL, blood pressure, diabetes, smoking, kidney function and blood pressure and statin treatment. — [Khan SS, Matsushita K, Sang Y, et al. Development and validation of the American Heart Association's PREVENT equations. Circulation. 2024;149:430-449. doi:10.1161/CIRCULATIONAHA.123.067626](https://doi.org/10.1161/CIRCULATIONAHA.123.067626)
- **Source:** Uses 10-year PREVENT-ASCVD risk categories: borderline 3% to <5%, intermediate 5% to <10%. — [Blumenthal RS, Morris PB, Gaudino M, et al. 2026 ACC/AHA Guideline on the Management of Dyslipidemia. Circulation. 2026. doi:10.1161/CIR.0000000000001423](https://doi.org/10.1161/CIR.0000000000001423)
- **Source:** Open-source implementation KORD's coefficients and variable transformations were taken from and tested against. — [Mayer MG. preventr: An implementation of the PREVENT and Pooled Cohort Equations (R package, CRAN).](https://cran.r-project.org/web/packages/preventr/)

## Health summary flags

Shown at the top of an appointment's questions. POM compares the last 2 weeks of wearable data with the previous 26 weeks and flags only these rules.

### Big recent jump in training

- **Flagged when:** A big recent jump in training: the last 7 days are more than 1.5 times the average of the 21 days before (acute:chronic ratio; this threshold is disputed)
- **Rule:** `summary.training_load`
- **Why:** Reported that injury risk rose sharply when the acute:chronic workload ratio went above about 1.5. — [Gabbett TJ. The training-injury prevention paradox: should athletes be training smarter and harder? Br J Sports Med. 2016;50(5):273-280. doi:10.1136/bjsports-2015-095788](https://doi.org/10.1136/bjsports-2015-095788)
- **Why:** Argues that training-load studies have conceptual and methodologic pitfalls that make them unsuitable for deciding how to use acute load, chronic load or their ratio to reduce injury risk, so ratio thresholds such as 1.5 are disputed. (Abstract) — [Training load and its role in injury prevention, part 2: conceptual and methodologic pitfalls. J Athl Train. 2020. doi:10.4085/1062-6050-501-19](https://doi.org/10.4085/1062-6050-501-19)

### Short sleep

- **Flagged when:** Average sleep in the last 2 weeks is under 7 hours
- **Rule:** `summary.sleep_short`
- **Why:** Adults should sleep 7 or more hours a night on a regular basis for optimal health. — [Watson NF, Badr MS, Belenky G, et al. Recommended amount of sleep for a healthy adult: a joint consensus statement of the American Academy of Sleep Medicine and Sleep Research Society. Sleep. 2015;38(6):843-844. doi:10.5665/sleep.4716](https://doi.org/10.5665/sleep.4716)

### Low exercise volume

- **Flagged when:** Exercise minutes in the last 2 weeks average under 150 a week
- **Rule:** `summary.activity_low`
- **Why:** Adults should do at least 150–300 minutes of moderate, or 75–150 minutes of vigorous, aerobic activity a week. — [Bull FC, Al-Ansari SS, Biddle S, et al. World Health Organization 2020 guidelines on physical activity and sedentary behaviour. Br J Sports Med. 2020;54(24):1451-1462. doi:10.1136/bjsports-2020-102955](https://doi.org/10.1136/bjsports-2020-102955)

### Blood pressure at or above 130/80

- **Flagged when:** The average of 2 or more blood pressure readings in the last 90 days is 130/80 mmHg or higher
- **Rule:** `summary.bp_high`
- **Why:** Defines high blood pressure as 130/80 mmHg or higher, based on the average of 2 or more readings on 2 or more occasions. — [2025 AHA/ACC/AANP/AAPA/ABC/ACCP/ACPM/AGS/AMA/ASPC/NMA/PCNA/SGIM Guideline for the Prevention, Detection, Evaluation and Management of High Blood Pressure in Adults. Hypertension. 2025;82(10):e212-e316. doi:10.1161/HYP.0000000000000249](https://doi.org/10.1161/HYP.0000000000000249)

### Irregular rhythm alert

- **Flagged when:** An irregular rhythm notification or an ECG classified as atrial fibrillation in the last 28 weeks
- **Rule:** `summary.irregular_rhythm`
- **Why:** In the Apple Heart Study, 34% of people notified of an irregular pulse who returned an ECG patch had atrial fibrillation. — [Perez MV, Mahaffey KW, Hedlin H, et al. Large-scale assessment of a smartwatch to identify atrial fibrillation. N Engl J Med. 2019;381(20):1909-1917. doi:10.1056/NEJMoa1901183](https://doi.org/10.1056/NEJMoa1901183)

### HRV outside your usual range

- **Flagged when:** Average HRV in the last 2 weeks is more than 2 SD from the previous 26 weeks
- **Rule:** `summary.hrv_shift`
- **Why:** In endurance athletes, sustained changes in HRV against their own baseline tracked fatigue and how well they adapted to training. — [Plews DJ, Laursen PB, Stanley J, Kilding AE, Buchheit M. Training adaptation and heart rate variability in elite endurance athletes: opening the door to effective monitoring. Sports Med. 2013;43(9):773-781. doi:10.1007/s40279-013-0071-8](https://doi.org/10.1007/s40279-013-0071-8)

### Resting heart rate outside your usual range

- **Flagged when:** Average resting heart rate in the last 2 weeks is more than 2 SD from the previous 26 weeks
- **Rule:** `summary.rhr_shift`
- **Why:** Resting heart rate above a person's usual level, measured by wearables, tracked influenza-like illness. — [Radin JM, Wineinger NE, Topol EJ, Steinhubl SR. Harnessing wearable device data to improve state-level real-time surveillance of influenza-like illness in the USA: a population-based study. Lancet Digit Health. 2020;2(2):e85-e93. doi:10.1016/S2589-7500(19)30222-5](https://doi.org/10.1016/S2589-7500(19)30222-5)

### Respiratory rate outside your usual range

- **Flagged when:** Average respiratory rate in the last 2 weeks is more than 2 SD from the previous 26 weeks
- **Rule:** `summary.rr_shift`
- **Why:** Night-time respiratory rate rose above personal baseline in people with COVID-19, often before symptoms began. — [Miller DJ, Capodilupo JV, Lastella M, et al. Analyzing changes in respiratory rate to predict the risk of COVID-19 infection. PLoS One. 2020;15(12):e0243693. doi:10.1371/journal.pone.0243693](https://doi.org/10.1371/journal.pone.0243693)

### Wrist temperature outside your usual range

- **Flagged when:** Average wrist temperature in the last 2 weeks is more than 2 SD from the previous 26 weeks
- **Rule:** `summary.temp_shift`
- **Why:** Rises in wearable-measured temperature above personal baseline helped detect the onset of COVID-19. — [Mason AE, Hecht FM, Davis SK, et al. Detection of COVID-19 using multimodal data from a wearable device: results from the first TemPredict Study. Sci Rep. 2022;12:3463. doi:10.1038/s41598-022-07314-0](https://doi.org/10.1038/s41598-022-07314-0)

## Training injury projection

The chance of an overuse injury over the next 28 days on the Training plan screen: 1 − exp(−rate × hours), with a run's hours multiplied by the published ratio when it is more than 10% longer than the longest run of the previous 30 days, or its week's mileage rises over 30%. A population average, not a personal prediction.

- Recreational runners: 7.7 running-related injuries per 1,000 h of running (95% CI 6.9–8.7). Used as the running base rate. — [Videbæk et al. 2015 · Sports Medicine · running injuries per 1,000 h](https://doi.org/10.1007/s40279-015-0333-8)
- A run >10–30%, >30–100% or >100% longer than the longest run of the previous 30 days had injury-rate ratios of 1.64, 1.52 and 2.28. — [Frandsen et al. 2025 · BJSM · single-run spikes, 5,200 runners](https://doi.org/10.1136/bjsports-2024-109380)
- Weekly distance up >30%: hazard ratio 1.59 (95% CI 0.96–2.66), not statistically significant. Used as weaker evidence. — [Nielsen et al. 2014 · JOSPT · weekly distance progression](https://vbn.aau.dk/da/publications/excessive-progression-in-weekly-running-distance-and-risk-of-runn)
- Progressing running intensity did not injure more runners than progressing volume, so pace and intensity are flagged but not counted. — [Ramskov et al. 2018 · Run Clever · intensity vs volume progression](https://doi.org/10.1136/bmjsem-2017-000333)
- Professional road cyclists, training: 1.23 injuries per 1,000 h (95% CI 0.8–1.7). Used as the cycling base rate. — [Fallon et al. 2025 · Sports · injury in professional cycling](https://doi.org/10.3390/sports13010020)
- Resistance-training injury incidence ranged from 0.21 to 18.9 per 1,000 h; traditional strength training was the safest form. KORD uses 1 per 1,000 h. — [Serafim et al. 2023 · injury incidence in resistance training](https://doi.org/10.1186/s13018-023-03781-x)
- More strength-training volume was linked to fewer sports injuries, so more strength training does not raise the projection. — [Lauersen et al. 2018 · BJSM · strength training to prevent injuries](https://doi.org/10.1136/bjsports-2018-099078)
- Hours and distance swum per week correlated with supraspinatus tendinopathy in elite swimmers. No per-hour injury rate, so swimming shows load flags only. — [Sein et al. 2010 · BJSM · swim volume and shoulder tendinopathy](https://doi.org/10.1136/bjsm.2008.047282)

## Calorie Target evidence (V14, clinical approval pending)

Reference catalogue only; the proposed calculation is not clinically validated.

- [Hall et al. (2011), quantification of the effect of energy imbalance on bodyweight](https://pubmed.ncbi.nlm.nih.gov/21872751/) · RESEARCH · 2026-12-07 — Weight response is dynamic; estimated planned deficit does not predict fixed weekly loss.
- [NIH/NIDDK, research behind the Body Weight Planner](https://www.niddk.nih.gov/research-funding/at-nih/labs-branches/laboratory-biological-modeling/integrative-physiology-section/research/body-weight-planner) · REFERENCE · 2026-12-07 — Dynamic body-weight model context only; no goal weight or weight trend is calculated by KORD.
- [AHA/ACC/TOS (2013), adult weight management guideline](https://pmc.ncbi.nlm.nih.gov/articles/PMC5819889/) · GUIDELINE · 2026-12-07 — Context for moderate restriction in eligible adults; KORD options and exclusion thresholds are not approved by this citation.
- [NIH/NIDDK, Body Weight Planner eligibility and limitations](https://www.niddk.nih.gov/health-information/weight-management/body-weight-planner) · REFERENCE · 2026-12-07 — Adult-only planning context; clinical suitability and restrictions require separate review.
- [Mifflin et al. (1990), resting energy expenditure equation](https://pubmed.ncbi.nlm.nih.gov/2305711/) · RESEARCH · 2026-12-07 — An equation estimates resting expenditure from weight, height, age and sex coefficient; it is not measured metabolism.
- [Frankenfield et al. (2005), predictive equations systematic review](https://pubmed.ncbi.nlm.nih.gov/15883556/) · RESEARCH · 2026-12-07 — Predictive equations have individual error; no individual accuracy guarantee.
- [Energy expenditure in humans (2024), Annual Review of Nutrition](https://doi.org/10.1146/annurev-nutr-062122-031443) · RESEARCH · 2026-12-07 — Expenditure has distinct components and varies across individuals and time.
- [Fuller et al. (2020), commercial wearable validity systematic review](https://pubmed.ncbi.nlm.nih.gov/32897239/) · RESEARCH · 2026-12-07 — Wearable energy estimates have limitations; do not treat them as ground truth.
- [Apple Watch accuracy, living systematic review and meta-analysis](https://doi.org/10.1038/s41746-025-02238-1) · RESEARCH · 2026-12-07 — Device measurement validity depends on the measurement and context.
- [Mountjoy et al. (2023), IOC REDs consensus](https://pubmed.ncbi.nlm.nih.gov/37752011/) · GUIDELINE · 2026-12-07 — Avoid conflicting restriction when adequate fuelling is important; specific KORD triggers require clinical approval.
- [Thomas, Erdman and Burke (2016), Nutrition and Athletic Performance](https://doi.org/10.1016/j.jand.2015.12.006) · GUIDELINE · 2026-12-07 — Training and competition fuelling matter; this is not a personalized intake prescription.
- [Herrmann et al. (2024), Adult Compendium update](https://pubmed.ncbi.nlm.nih.gov/38242596/) · RESEARCH · 2026-12-07 — Activity-specific standardized MET reference; individual energy and applicable population require review.
- [2024 Adult Compendium categories](https://pacompendium.com/adult-compendium/) · REFERENCE · 2026-12-07 — Candidate activity codes for reviewed models; no default intensity or code inferred.
- [Compendium of Physical Activities project](https://pacompendium.com/) · REFERENCE · 2026-12-07 — Population-specific references, including older adults; applicability must be established.
- [Kerksick et al. (2017), ISSN position stand on nutrient timing](https://doi.org/10.1186/s12970-017-0189-4) · GUIDELINE · 2026-12-07 — Training nutrition context; no universal calorie or timing prescription.
- [Garmin Connect+ Nutrition documentation](https://support.garmin.com/en-MY/?faq=yve3hAUsxU1IEzbzo91Gt6) · TECHNICAL · 2026-12-07 — Vendor comparison only; not clinical validation of KORD or a reason to add workout totals.
- [MacroFactor expenditure interpretation documentation](https://help.macrofactorapp.com/en/articles/26-how-should-i-interpret-changes-to-my-energy-expenditure) · TECHNICAL · 2026-12-07 — Vendor context for interpreting expenditure estimates; KORD does not calibrate to weight change in V1.
- [Apple HealthKit data types](https://developer.apple.com/documentation/healthkit/data-types) · TECHNICAL · 2026-12-07 — Quantity type semantics require verification; availability alone is not permission or complete coverage.
- [Apple HealthKit protecting user privacy](https://developer.apple.com/documentation/healthkit/protecting-user-privacy) · TECHNICAL · 2026-12-07 — Scoped HealthKit read and privacy contract; no inference of authorization from an empty response.
- [Apple HKStatistics source merging](https://developer.apple.com/documentation/healthkit/hkstatistics) · TECHNICAL · 2026-12-07 — Technical context for source-separated energy; not validation of KORD interval precedence.
- [Apple HealthKit authorizing access to health data](https://developer.apple.com/documentation/healthkit/authorizing-access-to-health-data) · TECHNICAL · 2026-12-07 — Permission requests are scoped and user initiated; actual reads remain gated.
- [Apple App Privacy Details](https://developer.apple.com/app-store/app-privacy-details/) · TECHNICAL · 2026-12-07 — On-device processing and collection distinction; actual privacy labels require owner audit.
- [Apple App Review Guidelines, Health and Health Research](https://developer.apple.com/app-store/review/guidelines/) · TECHNICAL · 2026-12-07 — Applicable health privacy and review obligations; not approval of the current app.
- [Expo runtime versions](https://docs.expo.dev/eas-update/runtime-versions/) · TECHNICAL · 2026-12-07 — Native capability and installed runtime must be verified before new permission paths.
- [Kingstinct HealthKit pinned quantity identifiers (16.2.0)](https://github.com/kingstinct/react-native-healthkit/blob/44e4de5e3cb6/packages/react-native-healthkit/src/generated/healthkit.generated.ts#L36-L104) · TECHNICAL · 2026-12-07 — Pinned API type contract; no new write permission.
- [Garmin Connect to Apple Health transfer](https://support.garmin.com/en-NZ/?faq=lK5FPB9iPF5PXFkIpFlFPA&productID=125677) · TECHNICAL · 2026-12-07 — Vendor documentation for export behavior; actual sample provenance and coverage require device review.
- [Oura Apple Health integration](https://support.ouraring.com/hc/en-us/articles/360025438734-Apple-Health-Integration) · TECHNICAL · 2026-12-07 — Vendor documentation for activity data; total expenditure is not automatically active energy.
- [WHOOP Apple Health integration](https://support.whoop.com/s/article/Apple-Health-Integration?language=en_US) · TECHNICAL · 2026-12-07 — Vendor integration description; verify active energy semantics, identity and coverage.
- [Google Health Apple Health integration](https://support.google.com/googlehealth/answer/17037331?hl=en-KY) · TECHNICAL · 2026-12-07 — Vendor export documentation; unsupported or unknown samples are not accepted active calories.

## Health Score evidence

Owner prototype; composite clinical validation pending.

- [AHA Life’s Essential 8](https://pubmed.ncbi.nlm.nih.gov/35766027/) · Review pending
- [FRIEND 2022 reference standards](https://doi.org/10.1016/j.mayocp.2021.08.020) · Review pending
- [Cardiorespiratory fitness umbrella review](https://pubmed.ncbi.nlm.nih.gov/38599681/) · Review pending
- [WHO physical activity guidelines](https://www.who.int/europe/news-room/fact-sheets/item/physical-activity) · Review pending
- [Steps and mortality, Paluch et al.](https://pubmed.ncbi.nlm.nih.gov/35247352/) · Review pending
- [Daily steps and health outcomes, Ding et al.](https://pubmed.ncbi.nlm.nih.gov/40713949/) · Review pending
- [AHA sleep duration guidance](https://www.heart.org/en/news/2022/06/29/sleep-joins-revamped-list-of-heart-health-essentials) · Review pending
- [Sleep regularity and mortality](https://doi.org/10.1093/sleep/zsad253) · Review pending
- [Resting heart rate reference](https://stacks.cdc.gov/view/cdc/12363) · Review pending
- [Apple Watch cardiorespiratory fitness](https://support.apple.com/en-us/108790) · Review pending
- [Consumer wearables in cardiology, JACC](https://doi.org/10.1016/j.jacc.2023.04.054) · Review pending
- [Apple Watch vital signs](https://support.apple.com/en-ie/120142) · Review pending
- [Apple Watch wrist temperature](https://support.apple.com/en-us/102674) · Review pending
- [Consumer sleep technology, AASM](https://pmc.ncbi.nlm.nih.gov/articles/PMC8636367/) · Review pending
- [NIDDK Body Weight Planner](https://www.niddk.nih.gov/health-information/weight-management/body-weight-planner) · Review pending
- [Activity monitor energy expenditure](https://pubmed.ncbi.nlm.nih.gov/30194221/) · Review pending
- [IOC REDs consensus statement](https://pubmed.ncbi.nlm.nih.gov/37752011/) · Review pending
- [REDs energy availability methods](https://bjsm.bmj.com/content/57/17/1136) · Review pending
- [AHA PREVENT calculator](https://professional.heart.org/en/guidelines-and-statements/prevent-calculator) · Review pending
- [Life’s Essential 8 scoring](https://pmc.ncbi.nlm.nih.gov/articles/PMC10503546/) · Review pending
- [IOC REDs consensus, full text](https://bjsm.bmj.com/content/57/17/1073) · Review pending
- [FRIEND 2015 legacy reference](https://doi.org/10.1016/j.mayocp.2015.07.026) · Review pending
- [Cycle phase and HRV](https://doi.org/10.3390/jcm8111946) · Review pending

## All sources

| Source | Type | Last reviewed |
| --- | --- | --- |
| [Blumenthal RS, Morris PB, Gaudino M, et al. 2026 ACC/AHA/AACVPR/ABC/ACPM/ADA/AGS/APhA/ASPC/NLA/PCNA Guideline on the Management of Dyslipidemia. Circulation. 2026. doi:10.1161/CIR.0000000000001423](https://doi.org/10.1161/CIR.0000000000001423) | guideline | 2026-10-20 |
| [Kronenberg F, Mora S, Stroes ESG, et al. Lipoprotein(a) in atherosclerotic cardiovascular disease and aortic stenosis: a European Atherosclerosis Society consensus statement. Eur Heart J. 2022. doi:10.1093/eurheartj/ehac361](https://doi.org/10.1093/eurheartj/ehac361) | consensus | 2026-10-20 |
| [Sniderman AD, Thanassoulis G, Glavinovic T, et al. Apolipoprotein B particles and cardiovascular disease: a narrative review. JAMA Cardiol. 2019;4(12):1287-1295. doi:10.1001/jamacardio.2019.3780](https://doi.org/10.1001/jamacardio.2019.3780) | study | 2026-10-20 |
| [Budoff MJ, Young R, Burke G, et al. Ten-year association of coronary artery calcium with atherosclerotic cardiovascular disease (ASCVD) events: the Multi-Ethnic Study of Atherosclerosis (MESA). Eur Heart J. 2018;39(25):2401-2408. doi:10.1093/eurheartj/ehy217](https://doi.org/10.1093/eurheartj/ehy217) | study | 2026-10-20 |
| [Khan SS, Matsushita K, Sang Y, et al. Development and validation of the American Heart Association's PREVENT equations. Circulation. 2024;149:430-449. doi:10.1161/CIRCULATIONAHA.123.067626](https://doi.org/10.1161/CIRCULATIONAHA.123.067626) | study | 2026-10-20 |
| [MedlinePlus, U.S. National Library of Medicine. How to Understand Your Lab Results.](https://medlineplus.gov/lab-tests/how-to-understand-your-lab-results/) | reference | 2026-10-20 |
| [Ozarda Y. Reference intervals: current status, recent developments and future considerations. Biochem Med (Zagreb). 2016;26(1):5-11. doi:10.11613/BM.2016.001](https://doi.org/10.11613/BM.2016.001) | study | 2026-10-20 |
| [American Diabetes Association Professional Practice Committee. 2. Diagnosis and Classification of Diabetes: Standards of Care in Diabetes—2026. Diabetes Care. 2026;49(Suppl 1):S27. doi:10.2337/dc26-S002](https://doi.org/10.2337/dc26-s002) | guideline | 2026-10-20 |
| [US Preventive Services Task Force. Screening for Prediabetes and Type 2 Diabetes: US Preventive Services Task Force Recommendation Statement. JAMA. 2021. doi:10.1001/jama.2021.12531](https://www.uspreventiveservicestaskforce.org/uspstf/recommendation/screening-for-prediabetes-and-type-2-diabetes) | guideline | 2026-10-20 |
| [Diabetes Prevention Program Research Group. Reduction in the incidence of type 2 diabetes with lifestyle intervention or metformin. N Engl J Med. 2002;346(6):393-403. doi:10.1056/NEJMoa012512](https://doi.org/10.1056/NEJMoa012512) | study | 2026-10-20 |
| [Kidney Disease: Improving Global Outcomes (KDIGO) CKD Work Group. KDIGO 2024 Clinical Practice Guideline for the Evaluation and Management of Chronic Kidney Disease. Kidney Int. 2024;105(4S):S117-S314.](https://kdigo.org/wp-content/uploads/2026/05/KDIGO-2024-CKD-Guideline-Summary-Recommendations-and-Practice-Points.pdf) | guideline | 2026-10-20 |
| [Kwo PY, Cohen SM, Lim JK. ACG Clinical Guideline: Evaluation of Abnormal Liver Chemistries. Am J Gastroenterol. 2017. doi:10.1038/ajg.2016.517](https://doi.org/10.1038/ajg.2016.517) | guideline | 2026-10-20 |
| [Pettersson J, Hindorf U, Persson P, et al. Muscular exercise can cause highly pathological liver function tests in healthy men. Br J Clin Pharmacol. 2008;65(2):253-259. doi:10.1111/j.1365-2125.2007.03001.x](https://doi.org/10.1111/j.1365-2125.2007.03001.x) | study | 2026-10-20 |
| [Rinella ME, Neuschwander-Tetri BA, Siddiqui MS, et al. AASLD Practice Guidance on the clinical assessment and management of nonalcoholic fatty liver disease. Hepatology. 2023. doi:10.1097/HEP.0000000000000323](https://doi.org/10.1097/HEP.0000000000000323) | guideline | 2026-10-20 |
| [Mairbäurl H. Red blood cells in sports: effects of exercise and training on oxygen supply by red blood cells. Front Physiol. 2013;4:332. doi:10.3389/fphys.2013.00332](https://doi.org/10.3389/fphys.2013.00332) | study | 2026-10-20 |
| [Ko CW, Siddique SM, Patel A, et al. AGA Clinical Practice Guidelines on the Gastrointestinal Evaluation of Iron Deficiency Anemia. Gastroenterology. 2020. doi:10.1053/j.gastro.2020.06.046](https://doi.org/10.1053/j.gastro.2020.06.046) | guideline | 2026-10-20 |
| [Hew-Butler T, Rosner MH, Fowkes-Godek S, et al. Statement of the 3rd International Exercise-Associated Hyponatremia Consensus Development Conference, Carlsbad, California, 2015. Br J Sports Med. 2015;49(22):1432.](https://bjsm.bmj.com/content/49/22/1432) | consensus | 2026-10-20 |
| [Erroneous potassium results: preanalytical causes, detection, and corrective actions. Crit Rev Clin Lab Sci. 2023. doi:10.1080/10408363.2023.2195936](https://doi.org/10.1080/10408363.2023.2195936) | study | 2026-11-05 |
| [Acute Care Testing (Radiometer). Pseudohyperkalemia (review, citing Don BR et al., N Engl J Med 1990;322:1290-1292).](https://acutecaretesting.org/en/articles/pseudohyperkalemia) | reference | 2026-10-20 |
| [National Institute for Health and Care Excellence. Thyroid disease: assessment and management. NICE guideline NG145 (2019, updated 2023). Recommendations 1.2.6, 1.2.8, 1.2.11, 1.5.1, 1.5.3–1.5.4.](https://www.nice.org.uk/guidance/ng145/chapter/Recommendations) | guideline | 2026-11-05 |
| [Effect of fasting and postprandial states on thyroid function test parameters and diagnostic interpretation: a systematic review and meta-analysis. Endocrine. 2026;91(1):351. doi:10.1007/s12020-026-04834-x](https://doi.org/10.1007/s12020-026-04834-x) | study | 2026-11-05 |
| [Interference of iron deficiency in glycated hemoglobin testing and its clinical implications: a systematic review and meta-analysis. Biochem Med (Zagreb). 2026. doi:10.11613/BM.2026.030503](https://doi.org/10.11613/BM.2026.030503) | study | 2026-11-05 |
| [Demay MB, Pittas AG, Bikle DD, et al. Vitamin D for the Prevention of Disease: An Endocrine Society Clinical Practice Guideline. J Clin Endocrinol Metab. 2024. doi:10.1210/clinem/dgae290](https://doi.org/10.1210/clinem/dgae290) | guideline | 2026-10-20 |
| [Gabbett TJ. The training-injury prevention paradox: should athletes be training smarter and harder? Br J Sports Med. 2016;50(5):273-280. doi:10.1136/bjsports-2015-095788](https://doi.org/10.1136/bjsports-2015-095788) | study | 2026-10-21 |
| [Training load and its role in injury prevention, part 2: conceptual and methodologic pitfalls. J Athl Train. 2020. doi:10.4085/1062-6050-501-19](https://doi.org/10.4085/1062-6050-501-19) | study | 2026-11-05 |
| [Watson NF, Badr MS, Belenky G, et al. Recommended amount of sleep for a healthy adult: a joint consensus statement of the American Academy of Sleep Medicine and Sleep Research Society. Sleep. 2015;38(6):843-844. doi:10.5665/sleep.4716](https://doi.org/10.5665/sleep.4716) | consensus | 2026-10-21 |
| [Bull FC, Al-Ansari SS, Biddle S, et al. World Health Organization 2020 guidelines on physical activity and sedentary behaviour. Br J Sports Med. 2020;54(24):1451-1462. doi:10.1136/bjsports-2020-102955](https://doi.org/10.1136/bjsports-2020-102955) | guideline | 2026-10-21 |
| [2025 AHA/ACC/AANP/AAPA/ABC/ACCP/ACPM/AGS/AMA/ASPC/NMA/PCNA/SGIM Guideline for the Prevention, Detection, Evaluation and Management of High Blood Pressure in Adults. Hypertension. 2025;82(10):e212-e316. doi:10.1161/HYP.0000000000000249](https://doi.org/10.1161/HYP.0000000000000249) | guideline | 2026-10-21 |
| [Plews DJ, Laursen PB, Stanley J, Kilding AE, Buchheit M. Training adaptation and heart rate variability in elite endurance athletes: opening the door to effective monitoring. Sports Med. 2013;43(9):773-781. doi:10.1007/s40279-013-0071-8](https://doi.org/10.1007/s40279-013-0071-8) | study | 2026-10-21 |
| [Radin JM, Wineinger NE, Topol EJ, Steinhubl SR. Harnessing wearable device data to improve state-level real-time surveillance of influenza-like illness in the USA: a population-based study. Lancet Digit Health. 2020;2(2):e85-e93. doi:10.1016/S2589-7500(19)30222-5](https://doi.org/10.1016/S2589-7500(19)30222-5) | study | 2026-10-21 |
| [Miller DJ, Capodilupo JV, Lastella M, et al. Analyzing changes in respiratory rate to predict the risk of COVID-19 infection. PLoS One. 2020;15(12):e0243693. doi:10.1371/journal.pone.0243693](https://doi.org/10.1371/journal.pone.0243693) | study | 2026-10-21 |
| [Mason AE, Hecht FM, Davis SK, et al. Detection of COVID-19 using multimodal data from a wearable device: results from the first TemPredict Study. Sci Rep. 2022;12:3463. doi:10.1038/s41598-022-07314-0](https://doi.org/10.1038/s41598-022-07314-0) | study | 2026-10-21 |
| [Perez MV, Mahaffey KW, Hedlin H, et al. Large-scale assessment of a smartwatch to identify atrial fibrillation. N Engl J Med. 2019;381(20):1909-1917. doi:10.1056/NEJMoa1901183](https://doi.org/10.1056/NEJMoa1901183) | study | 2026-10-21 |
