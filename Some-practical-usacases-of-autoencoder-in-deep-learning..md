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

### Autoencode Usecases
**1.Handwritten Digit Recognition Using Stacked Autoencoders**

Optical character recognition(OCR)  is the interpretation of handwritten or printed text into a format that can be processed mechanically  or  electronically.  OCR  has  been  researched  and  used since the early 1900s to convert printed text into machine processable data . The ability to process fixed font characters is well established but accuracy is hampered by the amount of noise in the image. Hand written or hand printed characters are a much more difficult problem than fixed font due to the noise and lack of consistency. In this paper we are exploring the use of a stacked autoencoders to function as an OCR. Details is given in the below source.

Source: http://csis.pace.edu/~ctappert/srd2017/2017PDF/c2.pdf
https://www.researchgate.net/publication/313955743_Bangla_handwritten_digit_recognition_using_autoencoder_and_deep_convolutional_neural_network


**2 Natural Language Processing**

Word Embeddings, Document Clustering, Machine Translation, Paraphrase Detection and many more. 

Source: https://www.doc.ic.ac.uk/~js4416/163/website/nlp/

**3. Sentiment Analysis Using Semi-Supervised Recursive Autoencoder**

Sentiment analysis is a growing field targeting to extract insights or subjective
conclusions from the sources like text or large amount of data.  Identifying the
sentiment from online text gives businesses and organizations insights into what
are main issues hitting the public opinion and what what they should focus on
improving  or  changing.   Getting  significant  attention  from  both  business  and
research communities, sentiment analysis has many potential applications like
summarizing user-reviews, brand-management and public relations management
of  business  organizations  and  governments.   Most  of  the  past  work  has  been
focused  on  classifying  the  data  in  two  classes:  positive  and  negative.   In  my
project, I aim to classify the data in five different classes: very positive, positive,
neutral, negative and very negative.

Source: https://pdfs.semanticscholar.org/f8a9/8d14b726fa9f71e308ac72c9458d82dfad96.pdf
https://pdfs.semanticscholar.org/6a14/92fe5022733078402612e3de2048ce85dce6.pdf 

**4. Bilingual Representations - Bilingual Autoencoders**

Source: https://www.doc.ic.ac.uk/~js4416/163/website/nlp/bilingual.html

5. 

Other Reference: 

http://robotics.stanford.edu/~quocle/tutorial2.pdf

Andrew NG Notes: https://web.stanford.edu/class/cs294a/sparseAutoencoder_2011new.pdf

http://www.academia.edu/19712443/Auto-Encoder_Motivation_architechture_and_Applications