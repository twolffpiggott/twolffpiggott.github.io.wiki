Taken from the Keras autoencoder tutorial at (https:  blog.keras.io building autoencoders in keras.html).

## Basic Autoencoder
The following is the code needed to set up a basic autoencoder in Keras.
```python
# import the necessary libraries
from keras.layers import Input, Dense
from keras.models import Model

# define the size of our particular (reshaped) image vectors
img_size = 784

# define the size of the encoded representation
encoding_dim = 32

# create a placeholder for the original input (from the data)
input_img = Input(shape=(img_size,))
# 'encoded' is the encoded representation of the input
encoded = Dense(encoding_dim, activation='relu')(input_img)
# 'decoded' is the lossy reconstruction of the input
decoded = Dense(img_size, activation='sigmoid')(encoded)

# Model that maps an input to its reconstruction
autoencoder = Model(input_img, decoded)

# Model that maps an input to its encoded representation
encoder = Model(input_img, encoded)

# create a placeholder for the encoded 32-dimensional input
encoded_input = Input(shape=(encoding_dim,))
# retrieve the last layer of the autoencoder model
decoder_layer = autoencoder.layers[-1]

# Decoder model that maps an encoded input to its reconstruction
decoder = Model(encoded_input, decoder_layer(encoded_input))

# set the autoencoder model up
autoencoder.compile(optimizer='adadelta', loss='binary_crossentropy')

# get the standard MNIST data
from keras.datasets import mnist
import numpy as np
(x_train, _), (x_test, _) = mnist.load_data()

x_train = x_train.astype('float32') / 255.
x_test = x_test.astype('float32') / 255.
x_train = x_train.reshape((len(x_train), np.prod(x_train.shape[1:])))
x_test = x_test.reshape((len(x_test), np.prod(x_test.shape[1:])))
print (x_train.shape)
print (x_test.shape)

# train autoencoder for 50 epochs
autoencoder.fit(x_train, x_train,
                epochs=50,
                batch_size=256,
                shuffle=True,
                validation_data=(x_test,y_test)

# encode and reconstruct the test images using the encoder and decoder models
encoded_imgs = encoder.predict(x_test)
decoded_imgs = decoder.predict(encoded_imgs)
```

## Convolutional Autoencoder
From here we'll jump into the more interesting concept of a convolutional autoencoder, also implemented from the Keras tutorial
```python
from keras.layers import Input, Dense, Conv2D, MaxPooling2D, UpSampling2D
from keras.models import Model
from keras import backend as K

# input placeholder
input_img = Input(shape=(28, 28, 1))

# encoded representation of the input
x = Conv2D(16, (3, 3), activation='relu', padding='same')(input_img)
x = MaxPooling2D((2, 2), padding='same')(x)
x = Conv2D(8, (3, 3), activation='relu', padding='same')(x)
x = MaxPooling2D((2, 2), padding='same')(x)
x = Conv2D(8, (3, 3), activation='relu', padding='same')(x)
encoded = MaxPooling2D((2, 2), padding='same')(x)

# decoded representation of the input
x = Conv2D(8, (3, 3), activation='relu', padding='same')(encoded)
x = UpSampling2D((2, 2))(x)
x = Conv2D(8, (3, 3), activation='relu', padding='same')(x)
x = UpSampling2D((2, 2))(x)
x = Conv2D(16, (3, 3), activation='relu')(x)
x = UpSampling2D((2, 2))(x)
decoded = Conv2D(1, (3, 3), activation='sigmoid', padding='same')(x)

autoencoder = Model(input_img, decoded)

encoder = Model(input_img, encoded)

# create a placeholder for an encoded input
encoded_input = Input(shape=(4, 4, 8))
# thought the layers might want a reshaped input
# encoded_input = Input(shape=(128,))

# retrieve the decoder layers and apply to each prev layer
num_decoder_layers = 7
decoder_layer = encoded_input
for i in range(-num_decoder_layers, 0):
    decoder_layer = autoencoder.layers[i](decoder_layer)

# create the decoder model
decoder = Model(encoded_input, decoder_layer)

autoencoder.compile(optimizer='adadelta', loss='binary_crossentropy')

from keras.datasets import mnist
import numpy as np

(x_train, _), (x_test, _) = mnist.load_data()

x_train = x_train.astype('float32') / 255.
x_test = x_test.astype('float32') / 255.
x_train = np.reshape(x_train, (len(x_train), 28, 28, 1))  # adapt this if using `channels_first` image data format
x_test = np.reshape(x_test, (len(x_test), 28, 28, 1))  # adapt this if using `channels_first` image data format

from keras.callbacks import TensorBoard

autoencoder.fit(x_train, x_train,
                epochs=50,
                batch_size=128,
                shuffle=True,
                validation_data=(x_test, x_test),
                callbacks=[TensorBoard(log_dir='/tmp/autoencoder')])
```