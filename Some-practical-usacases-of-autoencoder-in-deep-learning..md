### Feature learning or Representation learning 
A machine learning model can't directly see, hear, or sense input examples. Instead, you must create a representation of the data to provide the model with a useful vantage point into the data's key qualities. That is, in order to train a model, you must choose the set of features that best represent the data.

Feature learning is motivated by the fact that machine learning tasks such as classification often require input that is mathematically and computationally convenient to process. However, real-world data such as images, video, and sensor data has not yielded to attempts to algorithmically define specific features. An alternative is to discover such features or representations through examination, without relying on explicit algorithms. 

Example of features-
A feature is an individual measurable property or characteristic of a phenomenon being observed.

1. **_In spam detection algorithms_**, features may include the presence or absence of certain email headers, the email structure, the language, the frequency of specific terms, the grammatical correctness of the text.

2. **_In character recognition_**, features may include histograms counting the number of black pixels along horizontal and vertical directions, number of internal holes, stroke detection and many others.

3. **_In speech recognition_**, features for recognizing phonemes can include noise ratios, length of sounds, relative power, filter matches and many others.

4. **_In computer vision_**, there are a large number of possible features, such as edges and objects. 


### Autoencoder:

An _**autoencoder**_ is a type of artificial neural network used to learn efficient data codings in an unsupervised manner.The aim of an autoencoder is to learn a representation (encoding) for a set of data, typically for dimensionality reduction. Along with the reduction side, a reconstructing side is learnt, where the autoencoder tries to generate from the reduced encoding a representation as close as possible to its original input, hence its name.

### Different types of autoencoder
1. Denoising autoencoder
2. Sparse autoencoder
3. Variational autoencoder (VAE)
4. Contractive autoencoder (CAE)
5. Vanilla autoencoder
6. Multilayer autoencoder
7. Convolutional autoencoder
8. Regularized autoencoder

 