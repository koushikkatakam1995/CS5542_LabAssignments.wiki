**Submitted by:**

Koushik Katakam – 10

Team – 5

**Objective:** 

The main objective of this lab is to implement a bottom-up attention model to generate captions for an image.


**Introduction:**

Caption generation is the challenging artificial intelligence problem using NLP technique and computer vision. It requires the two pictures comprehension and language show from the field of Natural language processing. For sure, a depiction must catch the articles contained in a picture, yet it additionally should express how these items identify with one another, just as their characteristics and the exercises they are associated with.


**Technologies:**

Pycharm – IDE for executing the python files


**Packages used:**

* Tensorflow r1.0
* NLTK
* pandas
* MSCOCO images and captions.
* InceptionV4 
* PIL


**Screenshots of the obtained results:**

**Dataset:** We have used MSCOCO dataset for training the model. The image dataset is as follows


![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment4/Documentation/Dataset.png)

We have used inception model, an image recognition model that attained greater than 78.1% accuracy on the ImageNet dataset.

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment4/Documentation/Inception.png)

To implement attention-based model we have implemented various steps in the code.

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment4/Documentation/Features.png)
 
From this step we have obtained a features.npy file which extracted features of the images. Later this file, along with images is used to train the model and generate the captions.

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment4/Documentation/Vocab.png)

**Generating the captions:**

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment4/Documentation/Caption_Generation.PNG)

**Caption generation and scores results:**

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment4/Documentation/Output2.JPG)

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment4/Documentation/Output1.JPG)
 
**References:**

* Show and Tell: A Neural Image Caption Generator -Oriol Vinyals, Alexander Toshev, Samy Bengio, Dumitru Erhan
* https://arxiv.org/abs/1707.07998
