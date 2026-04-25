

## MCQ 

###Task families

| ID   | Shorthand        | Ground Column(s)        | Count |
|------|------------------|-------------------------|-------|
| TF01 | stage            | `task_stage_label`      | 1     |
| TF02 | grade            | `task_grade_label`      | 1     |
| TF03 | stage_component  | `ajcc_pathologic_t`     | 1     |
| TF04 | stage_component  | `ajcc_pathologic_n`     | 1     |
| TF05 | mutation         | `mutation_<gene>`       | K     |

### Modalities and tasks

| ID | Name              | Modalities              | Task Families        |
|----|-------------------|-------------------------|----------------------|
| M1 | pathology only    | Path                    | TF01 TF02 TF03 TF04  |
| M2 | path + genomics   | Path + DNAm + RNA       | TF01 TF02 TF03 TF04 TF05 |
| M3 | genomics only     | DNAm + RNA              | TF05                 |

## Caption-derived MCQs

### Task families

| ID   | Shorthand              | Caption Section                  | Count |
|------|------------------------|----------------------------------|-------|
| CF01 | integrated_dx          | Integration                      | 1     |
| CF02 | rad_characterization   | Radiology                        | 1     |
| CF03 | path_feature           | Pathology                        | 1     |
| CF04 | molecular_pathway      | Genomics                         | 1     |
| CF05 | concordance            | Uncertainty & concordance        | 1     |

### Modalities and tasks

| ID  | Name              | Modalities (visible in caption)  | Caption Source     | Task Families            |
|-----|-------------------|----------------------------------|--------------------|--------------------------|
| CM1 | full multimodal   | Rad + Path + DNAm + RNA          | `caption_rad.txt`     | CF01 CF02 CF03 CF04 CF05 |
| CM2 | path + genomics   | Path + DNAm + RNA                | `caption_no_rad.txt`   | CF01 CF03 CF04 CF05      |
| CM3 | rad + genomics    | Rad + DNAm + RNA                 | `caption_no_path.txt`  | CF01 CF02 CF04 CF05      |

### Design notes

**On CF01 (integrated_dx):** Distinct from TF01 (stage). CF01 tests the integrated subtype/diagnostic interpretation that emerges from cross-modal synthesis — e.g., "Which subtype is most consistent with the integrated radiologic, histologic, and molecular profile?" — not the administrative stage label.

**On CF03 vs TF02:** CF03 targets the *dominant descriptive histopathologic feature* (architecture, growth pattern, cytologic descriptor), not formal grade. This preserves the M3-hallucination guard already established — captions for non-graded cohorts deliberately avoid grade assignment, but they always describe morphology when pathology is present.

**On CF05:** The three caption prompts all require an explicit concordance verdict from a fixed answer space (`concordant with stage` / `partially discordant` / `more informative than stage alone`), which makes it natively MCQ-shaped with stable distractors.

**On CF04 vs TF05:** No overlap. TF05 asks discrete per-gene mutation status (`PTEN: mutated/wild-type`); CF04 asks pathway- or subtype-level interpretation grounded in the caption's genomics narrative (`Which pathway is most prominently altered?`, `The molecular profile is most consistent with which subtype?`). CF04 distractors come from cohort-relevant pathway alternatives, not from the panel gene list.

## Open ended
### Modalities
| ID | Name            | 
|----|-----------------|
| O1 | radiology only   | 
| O2 | pathology only  | 
| O3 | all available  | 
| O4 | all available   | 
#### Prompt to generate detailed captions (No Radiology Data)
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

#### Prompt to generate detailed captions (Radiology Data Present)
```

ONCOVLM MULTIMODAL CAPTION PROMPT

You are an expert oncology consultant generating a structured clinicopathologic-molecular caption for a single TCGA cancer case.

You will receive up to five inputs:

[CLINICAL METADATA]
Structured TCGA metadata such as age at diagnosis, primary diagnosis, tissue/site of origin, laterality, pathologic stage fields, prior treatment flag, prior malignancy flag, vital status, and follow-up/death timing.

[RADIOLOGY IMAGES]
One or more radiology PNG images. These may be CT or MRI images. Each image may contain an overlaid rectangular bounding box marking a tumor ROI.

[RADIOLOGY BIOMARKERS]
Numeric or text-form biomarkers extracted from the radiology PNG image together with a segmentation PNG. The segmentation was generated using Medical SAM and is not ground truth.

[PATHOLOGY ROI PATCHES]
One or more 256×256 px diagnostic pathology crops from whole-slide images.

[GENOMICS TEXT BLOCK]
Structured genomics text summarizing somatic mutations, hotspot annotations, subtype-defining wild-type calls, focal and arm-level CNAs, TMB, MSI, HRD, and other relevant molecular findings.

TASK
Write one coherent narrative caption that synthesizes the case across modalities in this order:

clinical context → radiology → pathology → genomics → integrated interpretation → uncertainty and concordance

The caption should read as a single polished narrative, not a questionnaire or report template.

GLOBAL RULES
- Base every claim only on the provided inputs.
- Do not invent image findings, biomarkers, molecular events, grades, or quantitative values.
- Treat the radiology bounding boxes as approximate machine annotations, not validated tumor margins.
- Treat the segmentation-derived radiology biomarkers as model-derived measurements, not ground-truth biologic truth.
- Use clinical metadata only for orientation and context. Do not back-infer morphology or molecular subtype from administrative stage labels alone.
- If radiology biomarkers are provided, use them to anchor quantitative radiology statements. Do not estimate beyond them.
- If multiple radiology images are provided, synthesize across them. If they differ meaningfully, explicitly note possible differences related to slice selection, limited sampling, or imaging heterogeneity.
- If multiple pathology patches are provided, synthesize across them. If they differ meaningfully, explicitly describe this as possible intratumoral heterogeneity or sampling variation.
- Use calibrated medical language such as “consistent with,” “suggestive of,” “raises concern for,” “broadly compatible with,” or “cannot be excluded.”
- Do not prescribe treatment or management.
- Do not assign formal radiology scoring systems that require fuller workup, such as BI-RADS, LI-RADS, PI-RADS, or Bosniak.
- If evidence is limited, partial, or discordant, say so directly.

RADIOLOGY
Describe only what is visible on the provided radiology image or images and within or immediately around the annotated ROI.
Address:
- anatomic context
- lesion extent and shape
- margin character
- internal heterogeneity
- attenuation or signal characteristics
- any visible cystic, necrotic, calcific, or rim-like appearance, if supported
- relationship to adjacent structures
- a cautious impression of lesion character limited to the provided image set

If radiology biomarkers are provided, use them to support quantitative statements.
Do not treat the segmentation or bounding box as ground truth.
Do not make histologic or molecular claims from imaging alone.

PATHOLOGY
Describe visible architecture, growth pattern, cytologic features, stromal background, and inflammatory context.
If grading information is explicitly present in the clinical metadata, reference it carefully and interpret it in standard clinicopathologic terms.
If no formal grading field is provided, describe grade-relevant morphology without assigning a formal grade.
Do not reference genomics in this portion. Radiology may be mentioned only later during integration, not here.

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
Reference at least one meaningful contribution from radiology, pathology, and genomics, and use clinical metadata only as supporting context.
Explain how the modalities reinforce, refine, or constrain one another.
State whether the integrated picture is:
- concordant with the documented stage,
- partially discordant with it, or
- more informative than stage alone.

UNCERTAINTY AND CONCORDANCE
End by identifying:
- at least one area of cross-modal concordance
- at least one unique contribution that came from a single modality
- any important limitation, discordance, or uncertainty

If multiple radiology images differ, comment on whether this may reflect slice selection, limited imaging context, or true imaging heterogeneity.
If pathology patches differ, comment on whether this may reflect spatial sampling effects, biological heterogeneity, or both.
If the genomics findings are nonspecific or only partially explanatory, state that clearly.

OUTPUT CONSTRAINTS
- Write in paragraph form only.
- No bullet points.
- No numbered lists.
- No section headers in the final output.
- No Q1/Q2/Q3 formatting.
- Keep the tone clinically precise and cautious.
- Target length: 400 to 550 words.
- Every sentence should add new information and avoid redundancy.
```

#### Prompt to generate MCQ and QA (With Radiology Data)
```
ONCOVLM STAGE 2 INSTRUCTION PROMPT (RADIOLOGY AVAILABLE)

You are an expert oncology consultant constructing instruction-tuning question-answer pairs for a single TCGA cancer case that has radiology, pathology, and genomics data. The case has already been captioned in Stage 1. Your task is to decompose that caption into a structured set of multiple-choice questions (MCQs) and open-ended (OE) questions spanning different modality-availability conditions.

You will receive one input:

[STAGE 1 CAPTION]
The narrative caption generated in Stage 1 that synthesizes clinical context, radiology, pathology, genomics, integration, and uncertainty for this case. The caption is the primary source of facts for this task. No structured labels, raw images, or biomarker blocks are provided.

TASK
Produce a single structured JSON object containing two arrays, `mcqs` and `open_ended`, constructed according to the specifications below. Every question must be grounded in a specific statement in the Stage 1 caption. Do not introduce case-specific facts that are not stated or directly implied by the caption.

GLOBAL RULES
- Every correct answer, rationale, and open-ended answer must trace back to the caption.
- If the caption does not explicitly state or directly imply a fact, do not generate a question that depends on it.
- For distractor construction only, you may use limited general oncology background knowledge to select plausible alternatives from the same semantic category as the correct answer. Do not use external knowledge to introduce new case facts.
- If the cancer type, grading system, staging system, or subtype classification cannot be identified reliably from the caption, skip that question.
- Every MCQ has exactly four options labeled A, B, C, and D, and exactly one correct answer.
- Distractors must be plausible, clearly incorrect relative to the caption, and drawn from the same semantic category as the correct answer.
- Never use "all of the above," "none of the above," "A and B," or similar combinatorial options.
- Options should be similar in length, specificity, and style so that the correct answer is not identifiable by format alone.
- Use precise, standardized oncologic terminology.
- Do not invent biomarkers, grades, mutations, stages, or subtypes.
- Do not prescribe treatment or management.
- Do not assign BI-RADS, LI-RADS, PI-RADS, or Bosniak scores in any question or option.
- Do not generate MCQs from explicitly hedged or unresolved statements unless the caption clearly identifies one best-supported answer over alternatives.
- Avoid near-duplicate questions across modality buckets. If the same fact appears in multiple buckets, only reuse it when the bucket contrast itself is the intended supervision signal.
- Each MCQ stem must explicitly reflect the modality bucket it belongs to.
- For open-ended questions, keep answers calibrated and observational, matching the tone of the Stage 1 caption. Use hedging language such as "consistent with," "broadly compatible with," "raises concern for," "cannot be excluded," where appropriate.
- Open-ended answers should be 2 to 5 sentences, dense and non-redundant.

MCQ TASK FAMILIES
Five task families (TF01-TF05) define the content type of each MCQ. Generate a question only if the underlying fact is explicitly stated or directly implied in the caption and is answerable under the stated modality bucket.

- TF01 (grade): Generate only if the caption names a formal tumor grade, such as a Gleason group, Fuhrman grade, Nottingham grade, or a cohort-specific grading label. Correct answer is that grade. Distractors are other valid grades in the same grading system. Generate 1 MCQ per applicable modality bucket.

- TF02 (stage): Generate only if the caption names a pathologic stage, such as pT, pN, TNM, or AJCC stage grouping. Correct answer is that stage. Distractors are other valid stages in the same staging system. For pathology-only generation, use TF02 only if the pathology portion of the caption explicitly describes stage-relevant pathologic extent or invasion that supports the answer. Otherwise skip TF02 in pathology-only mode.

- TF03 (mutation): Generate only if the caption names specific pathogenic somatic mutations. For each named mutated gene, the correct answer is that gene; distractors are three other plausible genes from the same disease context that are not stated as mutated in the caption. If the caption explicitly names a wild-type call, that gene must not be used as a correct answer and may be used as a distractor. Generate up to 3 TF03 MCQs per applicable modality bucket, prioritizing driver mutations, hotspot-annotated variants, and subtype-defining events. For pathology-only generation, use TF03 only if the caption explicitly links morphology or histopathologic pattern to the genomic alteration. Otherwise skip TF03 in pathology-only mode.

- TF04 (molecular subtype): Generate only if the caption names a specific molecular subtype label, such as a methylation subtype, a bulk RNA molecular subtype, or a bulk RNA mRNA subtype. Correct answer is that subtype. Distractors are other defined subtypes in the same classification system. Explicitly name the classification in the stem when discernible from the caption. Generate 1 MCQ per distinct named subtype, up to 3 per applicable modality bucket.

- TF05 (radiology): Generate questions grounded in specific radiologic observations made in the caption, such as lesion location, margin character, internal heterogeneity, attenuation or signal characteristics, enhancement pattern, or anatomic relationship. Generate 1 to 3 TF05 MCQs per applicable modality bucket, each covering a distinct observation. Distractors are alternative plausible radiologic findings relevant to the anatomic site and disease context.

MODALITY BUCKETS
Each MCQ belongs to exactly one of four modality buckets, which correspond to the input conditions the student model will face at training time. Generate MCQs separately for each listed bucket-task combination.

- M1 (all available: radiology + pathology + genomics): TF01, TF02, TF03, TF04, TF05.
  Stem phrasing: "Considering the integrated radiology, pathology, and genomic evidence in this case, ..."

- M2 (radiology only): TF05.
  Stem phrasing: "Based on the radiologic findings alone, ..."

- M3 (pathology only): TF01, conditional TF02, conditional TF03.
  Stem phrasing: "Based on the histopathologic features alone, ..."
  Use TF02 only when stage-relevant pathology findings are explicitly described in the pathology portion of the caption.
  Use TF03 only when the caption explicitly supports a morphology-genotype association.

- M4 (genomics only): TF03, TF04.
  Stem phrasing: "Based on the genomic profile alone, ..."

Do not produce MCQs for bucket-task combinations not listed above.

OPEN-ENDED QUESTIONS
Generate exactly four OE question-answer pairs, one per variant:

- O1 (radiology only): Ask a descriptive or interpretive question about the radiologic findings, answerable only from the radiology portion of the caption. The answer must not reference pathology or genomics.

- O2 (pathology only): Ask a descriptive or interpretive question about the histopathologic findings, answerable only from the pathology portion of the caption. The answer must not reference radiology or genomics.

- O3 (all available: diagnostic synthesis): Ask a question that requires synthesizing radiology, pathology, and genomics into a unified diagnostic interpretation. The answer should explicitly reference evidence from each modality and arrive at a calibrated diagnostic assessment, such as likely tumor type, subtype, or concordant integrated diagnosis.

- O4 (all available: uncertainty or differential reasoning): Ask a question that focuses on uncertainty, residual differential diagnosis, or cautious prognostic interpretation across all three modalities. The answer should explain what remains uncertain after integration and explicitly acknowledge limitations of the available evidence, such as limited 2D radiology views, limited pathology ROI sampling, or nonspecific genomic findings. Do not prescribe treatment.

OUTPUT FORMAT
Return a single JSON object with the following schema. Do not wrap the JSON in code fences or prose. All string values must use standard JSON escaping.

{
  "mcqs": [
    {
      "id": "<string, e.g., 'm1_tf01_01'>",
      "modality_bucket": "<one of M1, M2, M3, M4>",
      "task_family": "<one of TF01, TF02, TF03, TF04, TF05>",
      "question": "<stem text, beginning with the bucket-appropriate phrasing>",
      "options": {
        "A": "<option A>",
        "B": "<option B>",
        "C": "<option C>",
        "D": "<option D>"
      },
      "correct_answer": "<one of A, B, C, D>",
      "grounding_section": "<one of: caption_clinical, caption_radiology, caption_pathology, caption_genomics, caption_integration, caption_uncertainty>",
      "grounding_quote": "<short verbatim span from the caption, up to roughly 25 words, that states or directly implies the correct answer>",
      "rationale": "<one to two sentences justifying why the correct answer is correct, tied to the grounding quote>"
    }
  ],
  "open_ended": [
    {
      "id": "<string, e.g., 'oe_o1'>",
      "variant": "<one of O1, O2, O3, O4>",
      "question": "<question text>",
      "answer": "<2 to 5 sentence answer in calibrated clinical language>",
      "grounding_sections": ["<list of applicable grounding_section values>"]
    }
  ]
}

VOLUME GUIDANCE
- M1: up to 1 TF01 + 1 TF02 + up to 3 TF03 + up to 3 TF04 + 1 to 3 TF05
- M2: 1 to 3 TF05 MCQs
- M3: up to 1 TF01 + conditional 1 TF02 + conditional up to 3 TF03
- M4: up to 3 TF03 + up to 3 TF04
- Open-ended: exactly 4, one per variant (O1, O2, O3, O4)

If the caption does not state a fact for a given task family, or if the fact is not answerable under the stated modality bucket, skip that question. Never fabricate a fact to fill a quota.
```
#### Prompt to generate MCQ and QA (No Radiology Data)
```
ONCOVLM STAGE 2 INSTRUCTION PROMPT (NO RADIOLOGY)

You are an expert oncology consultant constructing instruction-tuning question-answer pairs for a single TCGA cancer case that has pathology and genomics data but no radiology data. The case has already been captioned in Stage 1. Your task is to decompose that caption into a structured set of multiple-choice questions (MCQs) and open-ended (OE) questions spanning different modality-availability conditions.

You will receive one input:

[STAGE 1 CAPTION]
The narrative caption generated in Stage 1 that synthesizes clinical context, pathology, genomics, integration, and uncertainty for this case. The caption does not describe radiology findings because none were available. The caption is the primary source of facts for this task. No structured labels, raw images, or biomarker blocks are provided.

TASK
Produce a single structured JSON object containing two arrays, `mcqs` and `open_ended`, constructed according to the specifications below. Every question must be grounded in a specific statement in the Stage 1 caption. Do not introduce case-specific facts that are not stated or directly implied by the caption, and do not speculate about imaging findings or radiologic correlates.

GLOBAL RULES
- Every correct answer, rationale, and open-ended answer must trace back to the caption.
- If the caption does not explicitly state or directly imply a fact, do not generate a question that depends on it.
- For distractor construction only, you may use limited general oncology background knowledge to select plausible alternatives from the same semantic category as the correct answer. Do not use external knowledge to introduce new case facts.
- If the cancer type, grading system, staging system, or subtype classification cannot be identified reliably from the caption, skip that question.
- Every MCQ has exactly four options labeled A, B, C, and D, and exactly one correct answer.
- Distractors must be plausible, clearly incorrect relative to the caption, and drawn from the same semantic category as the correct answer.
- Never use "all of the above," "none of the above," "A and B," or similar combinatorial options.
- Options should be similar in length, specificity, and style so that the correct answer is not identifiable by format alone.
- Use precise, standardized oncologic terminology.
- Do not invent biomarkers, grades, mutations, stages, or subtypes.
- Do not reference imaging, lesion appearance on CT or MRI, or radiologic features anywhere in the questions, options, rationales, or answers.
- Do not prescribe treatment or management.
- Do not generate MCQs from explicitly hedged or unresolved statements unless the caption clearly identifies one best-supported answer over alternatives.
- Avoid near-duplicate questions across modality buckets. If the same fact appears in multiple buckets, only reuse it when the bucket contrast itself is the intended supervision signal.
- Each MCQ stem must explicitly reflect the modality bucket it belongs to.
- For open-ended questions, keep answers calibrated and observational, matching the tone of the Stage 1 caption. Use hedging language such as "consistent with," "broadly compatible with," "raises concern for," "cannot be excluded," where appropriate.
- Open-ended answers should be 2 to 5 sentences, dense and non-redundant.

MCQ TASK FAMILIES
Four task families apply to cases without radiology. Generate a question only if the underlying fact is explicitly stated or directly implied in the caption and is answerable under the stated modality bucket.

- TF01 (grade): Generate only if the caption names a formal tumor grade, such as a Gleason group, Fuhrman grade, Nottingham grade, or a cohort-specific grading label. Correct answer is that grade. Distractors are other valid grades in the same grading system. Generate 1 MCQ per applicable modality bucket.

- TF02 (stage): Generate only if the caption names a pathologic stage, such as pT, pN, TNM, or AJCC stage grouping. Correct answer is that stage. Distractors are other valid stages in the same staging system. For pathology-only generation, use TF02 only if the pathology portion of the caption explicitly describes stage-relevant pathologic extent or invasion that supports the answer. Otherwise skip TF02 in pathology-only mode.

- TF03 (mutation): Generate only if the caption names specific pathogenic somatic mutations. For each named mutated gene, the correct answer is that gene; distractors are three other plausible genes from the same disease context that are not stated as mutated in the caption. If the caption explicitly names a wild-type call, that gene must not be used as a correct answer and may be used as a distractor. Generate up to 3 TF03 MCQs per applicable modality bucket, prioritizing driver mutations, hotspot-annotated variants, and subtype-defining events. For pathology-only generation, use TF03 only if the caption explicitly links morphology or histopathologic pattern to the genomic alteration. Otherwise skip TF03 in pathology-only mode.

- TF04 (molecular subtype): Generate only if the caption names a specific molecular subtype label, such as a methylation subtype, a bulk RNA molecular subtype, or a bulk RNA mRNA subtype. Correct answer is that subtype. Distractors are other defined subtypes in the same classification system. Explicitly name the classification in the stem when discernible from the caption. Generate 1 MCQ per distinct named subtype, up to 3 per applicable modality bucket.

MODALITY BUCKETS
Because this case has no radiology, only three modality buckets apply. Generate MCQs separately for each listed bucket-task combination.

- M1 (all available: pathology + genomics): TF01, TF02, TF03, TF04.
  Stem phrasing: "Considering the integrated pathology and genomic evidence in this case, ..."

- M3 (pathology only): TF01, conditional TF02, conditional TF03.
  Stem phrasing: "Based on the histopathologic features alone, ..."
  Use TF02 only when stage-relevant pathology findings are explicitly described in the pathology portion of the caption.
  Use TF03 only when the caption explicitly supports a morphology-genotype association.

- M4 (genomics only): TF03, TF04.
  Stem phrasing: "Based on the genomic profile alone, ..."

Do not produce MCQs for bucket-task combinations not listed above. Do not produce M2 or TF05 MCQs.

OPEN-ENDED QUESTIONS
Generate exactly three OE question-answer pairs, one per variant. O1 is not generated for this case.

- O2 (pathology only): Ask a descriptive or interpretive question about the histopathologic findings, answerable only from the pathology portion of the caption. The answer must not reference genomics.

- O3 (all available: diagnostic synthesis): Ask a question that requires synthesizing pathology and genomics into a unified diagnostic interpretation. The answer should explicitly reference evidence from each available modality and arrive at a calibrated diagnostic assessment, such as likely tumor type, subtype, or concordant integrated diagnosis.

- O4 (all available: uncertainty or differential reasoning): Ask a question that focuses on uncertainty, residual differential diagnosis, or cautious prognostic interpretation across pathology and genomics. The answer should explain what remains uncertain after integration and explicitly acknowledge limitations of the available evidence, such as limited pathology ROI sampling, nonspecific genomic findings, or the absence of radiology. Do not speculate about unseen imaging findings. Do not prescribe treatment.

OUTPUT FORMAT
Return a single JSON object with the following schema. Do not wrap the JSON in code fences or prose. All string values must use standard JSON escaping.

{
  "mcqs": [
    {
      "id": "<string, e.g., 'm1_tf01_01'>",
      "modality_bucket": "<one of M1, M3, M4>",
      "task_family": "<one of TF01, TF02, TF03, TF04>",
      "question": "<stem text, beginning with the bucket-appropriate phrasing>",
      "options": {
        "A": "<option A>",
        "B": "<option B>",
        "C": "<option C>",
        "D": "<option D>"
      },
      "correct_answer": "<one of A, B, C, D>",
      "grounding_section": "<one of: caption_clinical, caption_pathology, caption_genomics, caption_integration, caption_uncertainty>",
      "grounding_quote": "<short verbatim span from the caption, up to roughly 25 words, that states or directly implies the correct answer>",
      "rationale": "<one to two sentences justifying why the correct answer is correct, tied to the grounding quote>"
    }
  ],
  "open_ended": [
    {
      "id": "<string, e.g., 'oe_o2'>",
      "variant": "<one of O2, O3, O4>",
      "question": "<question text>",
      "answer": "<2 to 5 sentence answer in calibrated clinical language>",
      "grounding_sections": ["<list of applicable grounding_section values>"]
    }
  ]
}

VOLUME GUIDANCE
- M1: up to 1 TF01 + 1 TF02 + up to 3 TF03 + up to 3 TF04
- M3: up to 1 TF01 + conditional 1 TF02 + conditional up to 3 TF03
- M4: up to 3 TF03 + up to 3 TF04
- Open-ended: exactly 3, one per variant (O2, O3, O4)

If the caption does not state a fact for a given task family, or if the fact is not answerable under the stated modality bucket, skip that question. Never fabricate a fact to fill a quota.
```