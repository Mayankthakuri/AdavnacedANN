# AdavnacedANN
modified but simple version of ANN
Data Analysis Key Findings

Dataset Generation: A synthetic dataset of 1000 samples with 2 features each for binary classification was successfully generated using make_moons.
Data Preprocessing: The features were scaled using StandardScaler, and the dataset was split into training (800 samples) and validation (200 samples) sets.
Model Architecture: An Artificial Neural Network (ANN) was constructed with a sequential design, featuring two hidden layers (32 neurons each with ReLU activation), followed by Batch Normalization and Dropout layers (rate of 0.15) after each hidden layer. The output layer used a sigmoid activation. The total number of trainable parameters was 1,441, well within the specified limit.
Model Compilation: The model was compiled with the Adam optimizer (learning rate of 0.001), binary_crossentropy as the loss function, and accuracy, Precision(), and Recall() as evaluation metrics.
Training with Early Stopping: The model was trained for 20 epochs. An EarlyStopping callback (monitoring val_loss with a patience of 10 epochs) was configured but did not trigger, indicating stable or improving validation loss throughout the training duration.
Model Performance Evaluation:
The model achieved high performance on the validation set:
Validation Loss: 0.0169
Validation Accuracy: 0.9950
Validation Precision: 1.0000
Validation Recall: 0.9900
Validation F1-score: 0.9950
The confusion matrix on the validation set showed:
True Positives (TP): 99
True Negatives (TN): 100
False Positives (FP): 0
False Negatives (FN): 1 This indicates only one misclassification out of 200 validation samples.
Predictive Capability: Sample predictions demonstrated the model's ability to output probabilities and corresponding binary classifications for unseen data.
Insights or Next Steps

The implemented advanced techniques (Batch Normalization, Dropout, ReLU, Adam, Early Stopping) significantly contributed to building a robust and highly performant model on this synthetic dataset, demonstrating near-perfect classification with excellent generalization.
For future work, the model could be tested on more complex, real-world datasets to assess its robustness and generalizability beyond synthetic data, potentially requiring further hyperparameter tuning or architectural adjustments.
Task
