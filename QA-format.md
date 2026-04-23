We will use a universal schema regardless of question type and split (train, test or val)

### VQA format

```yaml
- case_id
- project_id              # TCGA project name, e.g. TCGA-LUAD
- question_id
- base_question_id        # same semantic question, different modality input
- split

- question_type           # mcq | qa
- generation_type         # from_ground_truth | from_caption
- task_category           # mutation | stage | grade | subtype | caption_pathology | ...
- task_id                 # mutation_tp53 | pathologic_stage | pathology_description | ...

- use_pathology
- use_radiology
- use_dnam
- use_rna

- question
- option_a                # nullable for open-ended
- option_b                # nullable for open-ended
- option_c                # nullable for open-ended
- option_d                # nullable for open-ended
- answer                  # semantic answer, not option letter

- caption_id              # nullable; for caption-generated questions
- ground_truth_source     # nullable; unified.parquet column(s), pipe-separated if multiple
- radiology_biomarker     # nullable; for cases with radiology

- pathology_feature_paths # array
- radiology_feature_paths # array
- dnam_feature_path
- rna_feature_path       


# populated for test rows, null otherwise
- pathology_roi_png_dir   # dir containing multiple pathology ROI PNGs
- radiology_view_png_dir  # dir containing selected radiology PNG views/slices
- dnam_text_summary
- rna_text_summary

```