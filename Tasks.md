## MCQ 

### Tasks families

| ID   | Shorthand     | Ground Column(s)                                                                 | Count |
|------|---------------|-----------------------------------------------------------------------------------|-------|
| TF01 | grade         | `task_grade_label`                                                                | 1     |
| TF02 | stage         | `task_stage_label`                                                                | 1     |
| TF03 | mutation      | `mutation_<gene>`                                                                 | K     |
| TF04 | mol_subtype   | `genomics_dna_methylation_subtype`, `genomics_rna_bulk_molecular_subtype`, `genomics_rna_bulk_subtype_mrna` | 1-3   |
| TF05 | radiology     | `tcia_modalities`, `tcia_body_parts`, future `task_radiology_*`                   | 1-3   |

### Modalities and tasks

| ID | Name            | Task Families        | 
|----|-----------------|----------------------|
| M1 | all available   | TF01 TF02 TF03 TF04 TF05 | 
| M2 | radiology only  | TF05                 | 
| M3 | pathology only  | TF01 TF02 TF03       | 
| M4 | genomics only   | TF03 TF04            | 
