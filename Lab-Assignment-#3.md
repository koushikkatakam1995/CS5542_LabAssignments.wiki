**Submitted by:**

Koushik Katakam – 10

Team – 5

**Objectives:** 

There are two objectives of the Lab assignment 3:
 
* Image Caption Generator
* Data Analytics based on Unsupervised Learning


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

**Create your own Show and Tell Model using your dataset.**

The dataset I have choosen is SBU. I have choosen SBU as it is flexible for accessing the data. The SBU dataset have a caption text file along with an image URL file which can be accessed easily.

The Screenshot of the dataset for the required keywords extracted is as follows:

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment1/Documentation/Screenshot%20(40).png)

A Show and Tell model is created for a Caption Generator technique. The output of the show and tell model is as follows.

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Caption_Generator/Output-1.JPG)

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Caption_Generator/Output-2.JPG)


**Sequence of steps required for show and tell model:**

* Initially when the show and tell model is executed a .pb extension file is generated which contains the model parameters
* Next step is that we have to train the model which needs the vocabulary file that contains all the words required in for the caption.
* When the model is trained it is tested by giving an input image to the model.
* The final captions are obtained.

**The screenshots of the show and tell model are as follows:**

_The requirements of the show and tell model_

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Caption_Generator/Requirements.JPG)

_The model functionality is described by the following snippet._

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Caption_Generator/Model%20Functionality.JPG)

* _load model_ function is used for loading the model using the os library. In case of any error that is handled by the catch block as an exception.
* _feed_image_ function generally feeds an image to LSTM model for predicting the next word in the caption generation.
* Along with the above two functions _inference_step_ function is available which is a softmax function implementation which is a final stage.

_Next functionality is Beam size.The screenshot of the Beam score is as follows:_

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Caption_Generator/Beam%20Size.JPG)

* As per the picture beam_size is 4 i.e., four captions per image are predicted with various probabilities.

_Next feture is BLEU score which generally determines a metric for evaluating the generated sentence which varies between 0 and 1._

_The screenshot is as follows:_

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Caption_Generator/BLEU%20Score.JPG)

**Sequence of steps for Data Analytics based on Unsupervised Learning**

* Various Clustering techniques have been implemented in this section which includes KMeans and EM clustering.
* Both represent the various clustering techniques when applied on unsupervised data clusters them accordingly.

**The screenshots of the techniques are as follows:**

_The output of KM_clustering is as follows:_

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Data_Analytics/output_km_clustering.JPG)

_The output of EM_clustering is as follows:_

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Data_Analytics/output_em_clustering.JPG)

_The code snippet for the KM_clustering technique:_

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Data_Analytics/km_Clustering-1.JPG)


* The above screenshot represents the input data along with setting the hadoop property.

![](https://github.com/koushikkatakam1995/CS5542_LabAssignments/blob/master/Lab_Assignment3/Documenation/Data_Analytics/km_Clustering-2.JPG)

* The code represents pushing the captions into a hash map and then clustering them accordingly, then storing the values in the form of csv file.
