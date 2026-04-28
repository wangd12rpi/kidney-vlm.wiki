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
# VQA parquet schema
# Note:
# - modality_combination_name is the named recipe that produced the row.
# - use_pathology/use_radiology/use_dnam/use_rna are the actual modalities used.
# - For MCQ rows, answer is semantic text, and answer_label is strictly derived
#   from which option field exactly matches answer.

case_id: string                         # TCGA case ID
project_id: string                      # TCGA project, e.g. TCGA-LUAD
question_id: int64                      # unique row/question ID
base_question_id: int64                 # same semantic question across modality variants
split: string                           # options: train | val | test

question_type: string                   # options: mcq | qa
generation_type: string                 # options: from_ground_truth | from_caption
task_category: string                   # e.g. mutation | stage | grade | subtype | caption_pathology
task_id: string                         # e.g. mutation_tp53 | pathologic_stage
modality_combination_name: string       # options: all_available | path_only | radiology_only

use_pathology: bool                     # actual row uses pathology evidence
use_radiology: bool                     # actual row uses radiology evidence
use_dnam: bool                          # actual row uses DNAm evidence
use_rna: bool                           # actual row uses RNA evidence

question: string                        # question text
option_a: string                        # MCQ option A; empty for open-ended/qa
option_b: string                        # MCQ option B; empty for open-ended/qa
option_c: string                        # MCQ option C; empty for open-ended/qa
option_d: string                        # MCQ option D; empty for open-ended/qa
answer: string                          # MCQ: must exactly match one non-empty option; qa: free text
answer_label: string                    # MCQ options: A | B | C | D, strictly based on matching answer option; empty for qa

caption_id: string                      # populated for caption-generated questions, otherwise empty
ground_truth_source: string             # unified.parquet column(s), pipe-separated if multiple
radiology_biomarker: string             # optional radiology biomarker text

pathology_feature_paths: list[string]   # one-layer list of pathology feature paths
radiology_feature_paths: list[string]   # one-layer list of radiology feature refs
dnam_feature_path: string               # DNAm feature path
rna_feature_path: string                # RNA feature path

pathology_roi_png_dir: string           # test fallback dir; empty otherwise
radiology_view_png_dir: string          # test fallback dir; empty otherwise
dnam_text_summary: string               # test fallback text; empty otherwise
rna_text_summary: string                # test fallback text; empty otherwise


```

### Caption Format

```yaml
- case_id       
- project_id                            # TCGA project name, e.g. TCGA-LUAD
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