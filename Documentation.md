# Documentation of the nano-keras library

## Overview

### [Models](#Models)

### [Layers](#Layers)

### [Optimizers](#Optimizers)

### [Loss functions](#Loss-functions)

### [Activation functions](#Activation-functions)

### [Weight regulizers](#Weight-regulizers)

## Models

#### In this section we'll cover the main part of nano-keras, the models available.

#### Currently there is only 1 available and that being the NN class available at 

```from nano_keras.models import NN```

#### The design and functionality of it is very simmilar to that of keras.models.Sequential as it also allows the user to stack layers on top of each other

#### Now with that out of the way let's get straight to what the NN class allows the user to do

#### Functions available:

##### [__init__](#NN.__init__())

##### [add](#NN.add())

##### [summary](#NN.summary())

##### [compile](#NN.compile())

##### [feed forward](#NN.feed_forward())

##### [backpropagate](#NN.backpropagate())

##### [train](#NN.train())

##### [evaluate](#NN.evaluate())

##### [save](#NN.save())

##### [load](#NN.load())

### NN.__init__()

#### NN.__init__ is the initalizer for the NN class used to create an instance of it

#### Usage example:

```py
from nano_keras.models import NN

model = NN()
```

#### Paramteres the function takes:

##### name (str): Name of the model. Defaults to NN

***

### NN.add()

#### NN.add() adds another layer to the model. It stacks them on top of each other as I haven't implemented anything other yet.

#### Note that the first layer has to be an [Input](#Input) layer

#### Usage example:

```py
from nano_keras.models import NN
from nano_keras.layers import Input, Dense

model = NN()

model.add(Input(5))
model.add(Dense(25, "relu"))
# You can add as many layers as you want
```

#### Parameters the function takes:

##### Layer (Layer): Instance of the layer you wish to add with all the required paramters set

***

### NN.summary()

#### NN.summary() is used to print out the model's architecture with all the output shapes, number of parameters and the name of the model

#### Usage example:

```py
from nano_keras.models import NN
from nano_keras.layers import Input, Dense

model = NN()
model.add(Input(5))
model.add(Dense(25, "relu", name="Hidden layer"))
model.add(Dense(5, "relu", name="Output layer"))

model.compile() # Used to compile the model and generate the weights. It is explained in the further part of the documentation

model.summary()

"""
It prints out the following:

Model: NN
_________________________________________________________________
Layer (type)                Output Shape              Param #
=================================================================
Input (Input)                (None, 5)                 0

Hidden layer (Dense)         (None, 25)                150

Output layer (Dense)         (None, 5)                 130

=================================================================
Total params: 280 (2.188 kb)
_________________________________________________________________
"""
```

#### Paramteres the function takes:

##### line_length (int): How long do you want the lines to be. Defaults to 65

***

## Layers

#### Information about how all the layers implemented in nano-keras work and how to use them

#### We'll cover: 

[Input](#Input)

[Dense](#Dense)

[Dropout](#Dropout)

[Flatten](#Flatten)

[Reshape](#Reshape)

[MaxPool1D](#MaxPool1D)

[MaxPool2D](#MaxPool2D)

[Conv1D](#Conv1D)

[Conv2D](#Conv2D)

***

### Input

#### The simplest layer we will cover in here, but one of the most important if not the most important

#### Input layer is responsible for getting training data and passing it to the next layers

#### In nano-keras it needs to be the first layer of the network as I haven't implemented input_shape paramter in any other layer

#### Usage example:

```py
from nano_keras.models import NN
from nano_keras.layers import Input

model = NN()
model.add(Input(input_shape = (28, 28, 1)))
```

#### Paramaters the layer takes:

##### input_shape (tuple | int): Input shape of the neural network. It's the shape of items in the dataset passed on to the model during training

##### name (str): Name of the layer, helps with debugging if you run into a problem. Defaults to Input

***

### Dense

#### Dense layer also known as fully connected layer connects every neuron from the previous layer to each neuron in the current layer forming a dense and a interconnected network

#### Each connection is associated with a weight, which the network adjusts during training to learn patterns and make predictions.

#### Usage example:

```py
from nano_keras.models import NN
from nao_keras.layers import Dense, Input

model = NN()
model.add(Input(input_shape=5))
model.add(Dense(units=5, activation="relu"))
```

#### Paramaters the layer takes:

##### units (int): The number of neurons in the current layer

##### activation (Activation | str): Activation function the layer should use. Activation functions introduce non-linearity to the model, allowing it to learn complex patterns.

##### weight_initialization (str): Weight initialization strategy the layer should use in order to generate the weights. Currently there are 3 options, those being: random, xavier, he. Default value is random

##### regulizer (Regulizer): Regulizer the model should use. We use this to punish the layer for having big weights. This helps if you are struggling with overfitting

##### name (str): Name of the layer, helps with debugging if you run into a problem. Defaults to Dense

***

### Dropout

#### Dropout layer drops connections between neurons to prevent over fitting

#### In nano_keras it is used the same as Dense layer but with the addition of the dropped connections

#### The dropped connections are set to 0

#### Usage example:

```py
from nano_keras.models import NN
from nano_keras.layers import Input, Dropout

model = NN()
model.add(Input(input_shape=5))
model.add(Dropout(units=25, activation="relu", dropout_rate = 0.2))
```

#### Parameters the layer takes

##### units (int): The number of neurons in the current layer

##### activation (Activation | str): Activation function the layer should use. Activation functions introduce non-linearity to the model, allowing it to learn complex patterns.

##### dropout_rate (float): The percentage of connections we should drop. Note that the number after the dot is the percentage, so for example 0.2 means 20%

##### weight_initialization (str): Weight initialization strategy the layer should use in order to generate the weights. Currently there are 3 options, those being: random, xavier, he. Default value is random

##### regulizer (Regulizer): Regulizer the model should use. We use this to punish the layer for having big weights. This helps if you are struggling with overfitting

##### name (str): Name of the layer, helps with debugging if you run into a problem. Defaults to Dropout

***

### Flatten

#### Flatten layer is used to flatten the output of the previous layer from a n dimensional array to 1 dimensional array

#### One of it's uses is in a CNN to pass the output of a 2d layer to a 1d layer

#### Usage example:

```py
from nano_keras.models import NN
from nano_keras.layers import Input, Flatten, Dense

model = NN()
model.add(Input((28, 28, 1)))
model.add(Flatten())
model.add(Dense(120, "relu"))
```

#### Paramters the layer takes:

##### name (str): Name of the layer, helps with debugging if you run into a problem. Defaults to Flatten

***

### Reshape

#### Reshape layer is used to change the shape of the output from the previous layer into a desired shape without changing it's values

#### Usage example:

```py
from nano_keras.models import NN
from nano_keras.layers import Input, Reshape

model = NN()
model.add(Input(25))
model.add(Reshape(target_shape=(5, 5, 1)))
```

#### Paramters the layer takes:

##### target_shape (tuple): Shape the layer should reshape the input into

##### name (str): Name of the layer, helps with debugging if you run into a problem. Defaults to Reshape

***

### MaxPool1D

#### MaxPool1D is a 1d pooling layer used to reduces the size of data passed to the next layer

#### It uses a small pooling window which it slides over the input data

#### It then picks the maximum value in the pool and places it in the output array

#### Usage example:

```py
from nano_keras.models import NN
from nano_keras.layers import Input, MaxPool2D

model = NN()
model = NN()
model.add(Input(10))
model.add(MaxPool1D(pool_size=2, strides=2)) # The output is (5,)
```

#### Parameters the layer takes:

##### pool_size (int): The size of the pooling window. The bigger it is the smaller the output will be. Defaults to 2

##### strides (int): Step of the pooling window. Also the bigger it is the smaller the output will be. Defaults to 2

##### name (str): Name of the layer, helps with debugging if you run into a problem. Defaults to MaxPool1D

***

### MaxPool2D

#### Another max pooling layer but this time for 2d data

#### Another change compared to MaxPool1D is that the pooling window is 2d

#### Usage example:

```py
from nano_keras.models import NN
from nano_keras.layers import Input, MaxPool2D

model = NN()
model.add(Input((28, 28, 1)))
model.add(MaxPool2D(pool_size=(2, 2) strides=(2, 2))) # Output is (14, 14, 1)
```

#### Parameters the layer takes:

##### pool_size (tuple): The size of the pooling window. The bigger it is the smaller the output will be. Defaults to (2, 2)

##### strides (tuple): Step of the pooling window. Also the bigger it is the smaller the output will be. Defaults to (2, 2)

##### name (str): Name of the layer, helps with debugging if you run into a problem. Defaults to MaxPool2D

***

### Conv1D

#### Conv1D is a 1d convolutional layer used to extract features from the input channels

#### It uses 1d kernel and filters to calculate the output. First the kernel slides over the data.

#### Then we use filters to perform a dot product between filters and data under the kernel

#### Usage example:
```py
from nano_keras.models import NN
from nano_keras.layers import Input, Conv1D

model = NN()
model.add(Input(28, 1))
model.add(Conv1D(filters=32, kernel_size=2, strides=2)) # Output is (14, 32)
```

#### Parameters the layer takes:

##### filters (int): Number of filters the layer should use. Defaults to 1

##### kernel_size (int): Size of the kernel the layer uses. The bigger it is the smaller the output. Defaults to 2

##### strides (int): By how much should the kernel move. The bigger it is the smaller the output. Defaults to 2

##### activation (Activation | str): Activation function the layer should use. Activation functions introduce non-linearity to the model, allowing it to learn complex patterns.

##### weight_initialization (str): Weight initialization strategy the layer should use in order to generate the weights. Currently there are 3 options, those being: random, xavier, he. Default value is he

##### regulizer (Regulizer): Regulizer the model should use. We use this to punish the layer for having big weights. This helps if you are struggling with overfitting

##### name (str): Name of the layer, helps with debugging if you run into a problem. Defaults to Conv1D

***

### Conv2D

#### Last layer currently implemented is Conv2D

#### It's the second convolutional layer in nano-keras, but this time it uses 2d kernel

#### Unlike the name says, it actually is meant for 3d data being for example: (height, width, channels) when it's an image

#### It's default implementation uses a kernel which slides over the input data and then performs a dot operation between filters and the data under the kernel.

#### But we can speed it up using the im2col technique which converts the image into columns which allows us to abandon for loops and instead use np.dot(weights, x).

#### Usage example:

```py
from nano_keras.models import NN
from nano_keras.layers import Input, Conv2D

model = NN()
model.add(Input((28, 28, 1)))
model.add(Conv2D(32, kernel_size=(2, 2), strides=(2, 2))) # Output is (14, 14, 32)
```

#### Parameters the layer takes:

##### filters (int): Number of filters the layer should use. Defaults to 1

##### kernel_size (tuple): Size of the kernel the layer uses. The bigger it is the smaller the output. Defaults to (2, 2)

##### strides (tuple): By how much should the kernel move. The bigger it is the smaller the output. Defaults to (2, 2)

##### activation (Activation | str): Activation function the layer should use. Activation functions introduce non-linearity to the model, allowing it to learn complex patterns.

##### weight_initialization (str): Weight initialization strategy the layer should use in order to generate the weights. Currently there are 3 options, those being: random, xavier, he. Default value is he

##### regulizer (Regulizer): Regulizer the model should use. We use this to punish the layer for having big weights. This helps if you are struggling with overfitting

##### name (str): Name of the layer, helps with debugging if you run into a problem. Defaults to Conv2D
***

## Optimizers

## Loss functions

## Activation functions

## Weight regulizers