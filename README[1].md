# Handwritten Digit Recognition (MNIST)

| Model | Test accuracy |
|---|---|
| Dense network | 97.27% |
| CNN | 98.70% |

**CNN** is better by **1.43 percentage points**.

## Sample images
![Samples](samples.png)

## Dense network
![Dense curves](dense_curves.png)

Final training accuracy was 98.69% and validation accuracy was 97.53%. Validation loss was lowest at epoch 5. Training is ahead of validation, suggesting mild overfitting, although validation loss was still at its best.

## CNN
![CNN curves](cnn_curves.png)

Final training accuracy was 99.56% and validation accuracy was 98.82%. Validation loss was lowest at epoch 5. Training is ahead of validation, suggesting mild overfitting, although validation loss was still at its best.

## Wrong predictions
![Mistakes](mistakes.png)
