## Gemma result problem

### Problem
The result for Gemma (using our projectors, but no fine-tuning) is very bad
1. the MCQ from caption results accuracy and F1 are all 0. 
2. the open-ended question response quality is very bad upon inspection. Full of filler words no actual information. 



### Reason
I think I figured out why Gemma is behaving this way. The problem is actually 2 separate problem from the projectors. I tested the projectors separately using the generic question (like "what is this")  and see the output if the model output makes sense. 

1. The radiology projector is completely broken. Causing the output to be random characters that make no sense as long as radiology projected tokens are present. This is why the MCQ from caption is all 0 since all of them include radiology (this is a error during labeling the problem's modality combination and should be fix). But MCQ from GT the results are not 0 because only a small part contain radiology. 

2. The 3 other projector are not broken and actually trained correctly. But they are unusable due to the different method/order the tokens are placed (this change does not affect qwen). Wen using the projector training order they perform as expected. But using the order that is used in finetune and evaluation on VQA it breaks the projector. specifically
When we train the projector the order is 
```xml
[projected tokens] + question + answer ...
```
When we do vlm finetune and evalutaion the order is 
```xml
<pathology_features>
[projected tokens]
</pathology_features>
<radiology_features>
[projected tokens]
</radiology_features>
...
question + answer ...
```
This order change does not effect Qwen but it make the Gemma projector useless after this order change. 

Since we only have 6 days left. I think we might have to drop Gemma for now. 