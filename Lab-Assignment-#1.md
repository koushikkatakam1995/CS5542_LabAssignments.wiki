**Submitted by:**

Koushik Katakam – 10

Team – 5

**Goals:**

The goals of the Lab Assignment 1:

* Based on the Project theme, download the dataset.
* Perform basic NLP operations namely Tokenization and Lemmatization on the downloaded captions.
* From the extracted data, report the image statistics.
* Perform feature extraction using SIFT algorithm on the image data.

**Technologies Used:**

Pycharm

**Packages Used:**

* nltk
* opencv-python
* numpy
* matplotlib
* tensorflow
* linecache

**Dataset:**

There are many datasets available online. From those, we have chosen SBU dataset in which the data is in the form of “URL’s” and “Captions”.

**Screenshots of Dataset URL’s and corresponding Captions:**


**Tokenization:**

* Tokenization generally tokenizes the sentence or a paragraph into corresponding words and stores them in the form of list. 
* There are two ways to do Tokenization namely word tokenization(word_tokenize) and sentence tokenization(sent_tokenize).
* Word Tokenization is used for extracting the required captions from the dataset.
* Using linecache package the urls are extracted after the process of tokenization and store them in the new file.

**Lemmatization:**

* Lemmatization generally produces the output of the word in its root form which can be either in the form of adjective, noun, verb. 
* We eliminate stopwords when we do lemmatization process.



