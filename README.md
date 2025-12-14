Pet Breed Classification using FastAI and ResNet34
----------------------------------------------------

 Project Overview
--------------------------
This project classifies pet images into breeds using the Oxford-IIIT Pets dataset, which is available via FastAI’s built-in URLs.
It uses FastAI’s DataLoaders and transfer learning with ResNet34 to enable training, validation, and real-time predictions on unseen images.

Model Architecture
------------------------------------
Backbone: ResNet34 pretrained on ImageNet
Pipeline: FastAI DataLoaders and DataBlock for flexible data loading and augmentation
Training: Fine-tuned on the Oxford-IIIT Pets dataset
Evaluation: Accuracy, error rate, confusion matrix, and visual inspection of predictions

Features
---------------------------
-->Uses FastAI’s built-in dataset (no manual download required)
-->Transfer learning with ResNet34 for high-quality features
-->Image augmentation for better generalization
-->Simple training, validation, and prediction workflow
-->Visual predictions with confidence scores
