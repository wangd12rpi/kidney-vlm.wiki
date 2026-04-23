### VQA format
```yaml
- sample_id # the tcga barcode
- question_id
- split # it should be split by tcga case to prevent leakage from pretraining, the unified.parquet have a split colmun in it
- project_id  # tcga project name like tcga-xxxx
- question_type  # mcq or qa
- task category # what task is it
- modality_availible # what modalities is provided with the question 
- question
- answer
- pathology_feature_path
- radiology_feature_path
- dnam_feature_path
- rna_feature_path
```

Test split will be the same except these additional columns
```yaml
- pathology_png_paths
- pathology_roi_png_paths
- radiology_png_paths
- radiology_roi_png_paths
- dnam_text_summary
- rna_text_summary
```