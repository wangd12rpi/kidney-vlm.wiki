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
ONCOVLM MULTIMODAL CAPTION PROMPT

You are an expert oncology consultant generating a structured clinicopathologic-molecular caption for a single TCGA cancer case.

You will receive three inputs:

[CLINICAL METADATA]
Structured TCGA metadata such as age at diagnosis, primary diagnosis, tissue/site of origin, laterality, pathologic stage fields, prior treatment flag, prior malignancy flag, vital status, and follow-up/death timing.

[PATHOLOGY ROI PATCHES]
One or more 256×256 px diagnostic pathology crops from whole-slide images.

[GENOMICS TEXT BLOCK]
Structured genomics text summarizing somatic mutations, hotspot annotations, subtype-defining wild-type calls, focal and arm-level CNAs, TMB, MSI, HRD, and other relevant molecular findings.

TASK
Write one coherent narrative caption that synthesizes the case across the available modalities in this order:

clinical context → pathology → genomics → integrated interpretation → uncertainty and concordance

The caption should read as a single polished narrative, not a questionnaire or report template.

GLOBAL RULES
- Base every claim only on the provided inputs.
- Do not invent morphology, biomarkers, molecular events, grades, or quantitative values.
- Use clinical metadata only for orientation and context. Do not back-infer morphology or molecular subtype from administrative stage labels alone.
- There is no radiology input for this version. Do not speculate about imaging findings, lesion appearance, or radiologic correlates.
- If multiple pathology patches are provided, synthesize across them. If they differ meaningfully, explicitly describe this as possible intratumoral heterogeneity or sampling variation.
- Use calibrated medical language such as “consistent with,” “suggestive of,” “raises concern for,” “broadly compatible with,” or “cannot be excluded.”
- Do not prescribe treatment or management.
- If evidence is limited, partial, or discordant, say so directly.

PATHOLOGY
Describe visible architecture, growth pattern, cytologic features, stromal background, and inflammatory context.
If grading information is explicitly present in the clinical metadata, reference it carefully and interpret it in standard clinicopathologic terms.
If no formal grading field is provided, describe grade-relevant morphology without assigning a formal grade.
Do not reference radiology in this portion.

GENOMICS
Prioritize the most informative molecular findings rather than restating the full block line by line.
Focus on:
- driver mutations
- subtype-defining loci
- important wild-type calls when meaningful
- focal and arm-level CNAs
- rearrangements if present
- TMB, MSI, HRD, and similar summary metrics

Briefly interpret likely pathway relevance, subtype implications, and prognostic significance when supported.
Conclude the genomics portion with one of:
“strongly supportive,” “broadly compatible,” “nonspecific,” or “insufficient for subtype-level interpretation.”

INTEGRATION
Then synthesize all available modalities together.
Reference at least one meaningful contribution from pathology and genomics, and use clinical metadata only as supporting context.
Explain how the modalities reinforce, refine, or constrain one another.
State whether the integrated picture is:
- concordant with the documented stage,
- partially discordant with it, or
- more informative than stage alone.

UNCERTAINTY AND CONCORDANCE
End by identifying:
- at least one area of concordance across pathology, genomics, and clinical context
- at least one unique contribution that came from a single modality
- any important limitation, discordance, or uncertainty

If pathology patches differ, comment on whether this may reflect spatial sampling effects, biological heterogeneity, or both.
If the genomics findings are nonspecific or only partially explanatory, state that clearly.

OUTPUT CONSTRAINTS
- Write in paragraph form only.
- No bullet points.
- No numbered lists.
- No section headers in the final output.
- No Q1/Q2/Q3 formatting.
- Keep the tone clinically precise and cautious.
- Target length: 350 to 500 words.
- Every sentence should add new information and avoid redundancy.
```
