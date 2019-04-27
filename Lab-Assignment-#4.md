**Submitted by:**

Koushik Katakam – 10

Team – 5

**Objective:** 

The main objective of this lab is to implement a bottom-up attention model to generate captions for an image.


**Introduction:**


**Technologies:**

Pycharm – IDE for executing the python files

IntelIJ - IDE for executing the Scala files


**Packages used:**

* nltk
* opencv-python
* numpy
* matplotlib
* Tensorflow
* PyRouge
* BLEU score
* Show and tell model
* PIL
* Logging
* Heapq

**Explanation of Objective-1:**

Create your own Show and Tell Model using your dataset.

Generate captions for your own dataset using theShow and Tellmodel.

Report your accuracy in BLEU, CIDER, METEOR and ROGUE measures.


A Stony Brook University(SBU) dataset has been  choosen as it contains two files namely image data and text data. In the SBU dataset the image data is in the form of text data ehich contains urls and the captions data is in the form of text file. This dataset is choosen because accessing a text file is easier compared to any other files.

The caption data for the required keywords:

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment1/Documentation/Screenshot%20(40).png)

A Show and Tell model is created for a Caption Generator technique. The output of the show and tell model is as follows.

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Caption_Generator/Output-1.JPG)

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Caption_Generator/Output-2.JPG)


**Sequence of steps required for show and tell model:**

* A .pb file for the model is generated when the model is first executed which contains the model parameters
* After creating a model we need to train the model with the necessary vocabulary file i.e., word count file.
* After training the model, testing is done with different images and then captions are generated.

**The screenshots of the show and tell model are as follows:**

The requirements of the show and tell model

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Caption_Generator/Requirements.JPG)

The model functionality is described by the following snippet.

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Caption_Generator/Model%20Functionality.JPG)

* _load model_ function in the above screenshot is for loading the model. Try and catch block is used inorder to handle exceptions.
* _feed_image_ function generally feeds an image to LSTM model for predicting the next word in the caption generation.
* _inference_step_ function is available which is a softmax function implementation which is a final stage.

The screenshot of the Beam score is as follows:

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Caption_Generator/Beam%20Size.JPG)

* Beam size generally defines the number of captions to be generated for each image. From the above screenshot as beam size is 4, it generates 4 captions.

_Next feature is BLEU score which generally determines a metric for evaluating the generated sentence which varies between 0 and 1._

The screenshot is as follows:

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Caption_Generator/BLEU%20Score.JPG)

**Explanation of Objective-2:**

**Sequence of steps for Data Analytics based on Unsupervised Learning**

* The major goal is to implement various clustering techniques where we have been implemented KMeans and EM clustering.
* This  is implemented on unsupervised data.

**The screenshots of the techniques are as follows:**

The output of KM_clustering is as follows:

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Data_Analytics/output_km_clustering.JPG)

The output of EM_clustering is as follows:

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Data_Analytics/output_em_clustering.JPG)

The code snippet for the KM_clustering technique:

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Data_Analytics/km_Clustering-1.JPG)


* The above screenshot represents the input data along with setting the hadoop property.

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Data_Analytics/km_Clustering-2.JPG)

* The code represents pushing the captions into a hash map.
* After storing them into map respective clustering is done and results are stored in a csv file.