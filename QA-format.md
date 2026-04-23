We will use a universal schema regardless of question type and split (train, test or val)

### VQA format
```yaml
- case_id
- cancer_type            # TCGA project name
- question_id
- base_question_id       # id based on semantic question (same base id for same question but different modality input)
- split

- question_type          # mcq | qa
- generation_type        # from_ground_truth | from_caption
- task_category          # mutation | stage | grade | subtype | caption_pathology | ...
- task_evidence          # nullable for from_caption. example: mutation_tp53, task_stage_label, etc.

- use_pathology
- use_radiology
- use_dnam
- use_rna

- question
- option_a               # nullable for open-ended
- option_b               # nullable for open-ended
- option_c               # nullable for open-ended
- option_d               # nullable for open-ended
- answer

- caption_id             # nullable; for caption-generated questions
- ground_truth_source    # nullable; unified.parquet column(s), pipe-separated if multiple

- pathology_feature_path
- radiology_feature_path
- dnam_feature_path
- rna_feature_path

# the following in for test split only 

- pathology_roi_dir      # dir to the pathology ROI directory with multiple ROIs
- radiology_view_dir     # dir to the pathology ROI directory with multiple ROIs
- dnam_text_summary
- rna_text_summary
```