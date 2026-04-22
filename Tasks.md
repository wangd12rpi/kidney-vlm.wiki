## MCQ 

### Tasks families

| ID   | Shorthand     | Ground Column(s)                                                                 | Count |
|------|---------------|-----------------------------------------------------------------------------------|-------|
| TF01 | grade         | `task_grade_label`                                                                | 1     |
| TF02 | stage         | `task_stage_label`                                                                | 1     |
| TF03 | mutation      | `mutation_<gene>`                                                                 | K     |
| TF04 | mol_subtype   | `genomics_dna_methylation_subtype`, `genomics_rna_bulk_molecular_subtype`, `genomics_rna_bulk_subtype_mrna` | 1-3   |
| TF05 | radiology     | TDB                   | 1-3   |

### Modalities and tasks

| ID | Name            | Task Families        | 
|----|-----------------|----------------------|
| M1 | all available   | TF01 TF02 TF03 TF04 TF05 | 
| M2 | radiology only  | TF05                 | 
| M3 | pathology only  | TF01 TF02 TF03       | 
| M4 | genomics only   | TF03 TF04            | 

## Open ended

| ID | Name            | 
|----|-----------------|
| O1 | radiology only   | 
| O2 | pathology only  | 
| O3 | all available  | 
| O4 | all available   | 

#### Prompt to generate detailed captions (copied from the email)
```
Global rules:
1. Only describe findings visible in the images or directly supported by the provided biomarkers, genomics fields, or clinical report.
2. Do not infer treatment history, response, metastasis, prognosis, or outcome unless explicitly supported.
3. Anchor every quantitative claim to a specific value from the provided biomarker blocks.
4. Use calibrated diagnostic language throughout — distinguish confident findings from plausible interpretations.
5. Treat genomics as molecular evidence, not visual evidence.
6. If evidence is limited, absent, or partially discordant, state this briefly and explicitly rather than inferring.
7. Distinguish findings derived from image features vs. biomarker values vs. genomics data vs. clinical report.
8. Do not introduce information from parametric knowledge that is not supported by the provided inputs.
 
Q1 — Radiology Description
Describe the radiology image. Identify the visible anatomy, the lesion within the region of interest, its spatial relationship to surrounding structures, and its most important morphological, density, signal, or intensity characteristics. Interpret the 2–3 most diagnostically relevant radiology biomarkers in clinical context.
 
Modality-specific guidance:
- CT: attenuation, enhancement pattern, heterogeneity, necrosis, calcification, fat, margins, local extension.
- MRI: signal characteristics on available sequences, heterogeneity, diffusion or contrast findings if available, relation to adjacent structures.
- Mammogram: mass shape, margins, density, asymmetry, architectural distortion, calcification pattern.
 
Constraints:
- Confine description to what is observable on this single slice or view; explicitly qualify any inference requiring volumetric or multi-phase data.
- Do not make definitive histologic or molecular claims from radiology alone.
- Do not reference pathology or genomics.
 
 
Q2 — Pathology Description
Describe the histopathology image. Characterize tissue architecture, predominant growth pattern, cytologic morphology, and notable stromal or inflammatory features within the region of interest. Interpret the 2–3 most diagnostically relevant pathology biomarkers to support an assessment of subtype, differentiation grade, or nuclear grade where the evidence permits.
 
Constraints:
- Use standard histopathology terminology.
- Remain observational: describe what is present rather than asserting a final diagnosis.
- Do not reference radiology or genomics.
 
Q3 — Genomics Characterization
Interpret the structured genomics findings for this case. Summarize the most diagnostically or biologically meaningful alterations — driver mutations, copy number events, fusions, or expression-based classifications — and explain what they suggest about tumor subtype, pathway activation, receptor status, molecular class, or prognostic risk group.
 
Constraints:
- Prioritize only the most informative alterations; do not restate the genomics block line by line.
- Conclude with an explicit confidence statement: whether the genomics profile is strongly supportive, broadly compatible, nonspecific, or insufficient for subtype-level interpretation.
- Do not speculate beyond what the genomics data supports.
 
Q4 — Cross-Modal Integration
Using the radiology, pathology, and genomics findings together, synthesize what the combined evidence most strongly supports about this lesion's identity, grade, stage, and biological behavior.
 
Constraints:
- Reference at least one specific finding from each of radiology, pathology, and genomics.
- Explain how the modalities strengthen, refine, or constrain each other.
- This must contain reasoning that could not be produced from any single modality alone — focus on synthesis, not repetition.
 
Q5 — Concordance, Complementarity, and Uncertainty
Compare the contributions of radiology, pathology, and genomics in this case.
 
Constraints:
- State at least one area of concordance across modalities.
- State at least one complementary (non-overlapping but consistent) contribution.
- If discordance exists, assess whether it reflects a true biological phenomenon, a sampling limitation (single slice, single patch), or insufficient data. Do not force discordance.
- Do not frame one modality as inherently superior.
 
Output instructions:
Combine your answers into a single coherent clinicopathologic-molecular narrative in paragraph form.
 
Flow: radiology → pathology → genomics → integrated interpretation → concordance/complementarity/uncertainty.
 
Requirements:
- Output only the final integrated narrative. No Q1–Q5 headers, no bullets, no question-answer format.
- Maintain clinical register throughout.
- Remove redundancy across sections.
- Target length: 300–400 words
```