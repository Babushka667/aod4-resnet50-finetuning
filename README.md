# aod4-resnet50-finetuning

Open [AOD4_ResNet50_Fine_Tuning.ipynb](AOD4_ResNet50_Fine_Tuning.ipynb) for the training code, learning curves, per-class metrics, and confusion matrix.

The model classifies airplane, bird, drone, and helicopter crops. I fine-tuned the final ResNet-50 stage and the classifier using the splits from my data preparation segment.

The best checkpoint was selected at epoch 2 with 93.86% validation accuracy. It achieved 92.19% accuracy and a macro F1 score of 0.9220 on 4,635 held-out test crops.
