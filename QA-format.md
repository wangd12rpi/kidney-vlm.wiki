We will use a universal schema regardless of question type and split (train, test or val). But use 2 different files.

- VQA questions are stored in two parquet files:
  - `data/vqa/gt_mcq_questions.parquet`
  - `data/vqa/caption_questions.parquet`

- Both files use the exact same schema/columns.

- The files are separated only by generation source:
  - `gt_mcq_questions.parquet`: procedural MCQs from `unified.parquet` ground-truth columns.
  - `caption_questions.parquet`: GPT questions from detailed captions; can be MCQ or open-ended QA.

- Train/val/test are not separate files. They are all stored together and distinguished by the `split` column.

- A merged file can be generated later, but these two files are the source artifacts.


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
- modality_combination_name # all_available | path_only | radiology_only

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

### Caption Format

```yaml
- case_id       
- project_id               # TCGA project name, e.g. TCGA-LUAD
- question_id        
- question_type
            
- use_pathology            
- use_radiology            
- use_dnam            
- use_rna
            
- caption           
 
- radiology_imagepaths        
- radiology_biomarker        
- pathology_imagepaths
        
- pathology_feature_paths     
- radiology_feature_paths     
- dnam_feature_path        
- rna_feature_path           
```