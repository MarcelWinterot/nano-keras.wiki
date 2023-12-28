# List of all features in nano-keras

## Overview

### [Models](#models-1)

### [Layers](#layers-1)

### [Activation functions](#activation-functions-1)

### [Loss functions](#loss-functions-1)

### [Optimizers](#optimizers-1)

### [Callbacks](#callbacks-1)

### [Regulizers](#regulizers-1)

### [Parameter initializers](#parameter-initializers-1)

## Models

### 1. [NN](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/models.py) - my version of keras.models.Sequential

## Layers

### 1. [Input](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/layers/Input.py)

### 2. [Dense](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/layers/Dense.py)

### 3. [Dropout](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/layers/Dropout.py)

### 4. [Conv1D/2D](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/layers/Conv.py)

### 5. [MaxPool1D/2D](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/layers/PoolingLayers.py)

### 6. [MinPool1D/2D](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/layers/PoolingLayers.py)

### 7. [AvgPool1D/2D](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/layers/PoolingLayers.py) 

### 8. [Flatten](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/layers/Flatten.py)

### 9. [Reshape](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/layers/Reshape.py)

### 10. [LSTM](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/layers/LSTM.py)

### 11. [GRU](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/layers/GRU.py)

### 12. [Embedding](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/layers/Embedding.py)

### 13. [MultiHeadAttention](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/layers/MultiHeadAttention.py)

## Activation functions

### 1. [Sigmoid](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/activations/Sigmoid.py)

### 2. [Tanh](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/activations/Tanh.py)

### 3. [ReLU](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/activations/ReLU.py)

### 4. [LeakyReLU](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/activations/LeakyReLU.py)

### 5. [ELU](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/activations/ELU.py)

### 6. [Softmax](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/activations/Softmax.py)

## Loss functions

### 1. [Mean absolute error](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/losses/MAE.py)

### 2. [Mean squared error](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/losses/MSE.py)

### 3. [Binary cross entropy](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/losses/BCE.py)

### 4. [Categorical cross entropy](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/losses/CCE.py)

### 5. [Hinge loss](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/losses/Hinge.py)

### 6. [Huber loss](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/losses/Huber.py)

## Optimizers

### 1. [SGD](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/optimizers/SGD.py)

### 2. [Adam](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/optimizers/Adam.py)

### 3. [Adadelta](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/optimizers/Adadelta.py)

### 4. [Adagrad](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/optimizers/Adagrad.py)

### 5. [NAdam](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/optimizers/NAdam.py)

### 6. [RMSProp](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/optimizers/RMSProp.py)

### 7. [Adafactor](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/optimizers/Adafactor.py)

### 8. [AdaMax](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/optimizers/AdaMax.py)

### 9. [AdamW](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/optimizers/AdamW.py)

### 10. [Ftrl](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/optimizers/Ftrl.py)

## Callbacks

### 1. [EarlyStopping](https://github.com/MarcelWinterot/nano-keras/tree/main/nano_keras/callbacks/EarlyStopping.py)

### 2. [CSVLogger](https://github.com/MarcelWinterot/nano-keras/tree/main/nano_keras/callbacks/CSVLogger.py)

### 3. [LearningRateScheduler](https://github.com/MarcelWinterot/nano-keras/tree/main/nano_keras/callbacks/LearningRateScheduler.py)

## Regulizers

### 1. [L1](https://github.com/MarcelWinterot/nano-keras/tree/main/nano_keras/regulizers/L1.py)

### 2. [L2](https://github.com/MarcelWinterot/nano-keras/tree/main/nano_keras/regulizers/L2.py)

### 3. [L1L2](https://github.com/MarcelWinterot/nano-keras/tree/main/nano_keras/regulizers/L1L2.py)

## Parameter initializers

### 1. [Random Normal/Uniform](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/initializers/RandomInitializers.py)

### 2. [Xavier/Gloriot Normal/Uniform](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/initializers/RandomInitializers.py)

### 3. [He Normal/Uniform](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/initializers/RandomInitializers.py)

### 4. [Ones/Zeros](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/initializers/ConstantInitializer.py)

### 5. [Constant](https://github.com/MarcelWinterot/nano-keras/blob/main/nano_keras/initializers/ConstantInitializer.py)