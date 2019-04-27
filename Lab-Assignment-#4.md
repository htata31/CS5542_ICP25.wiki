# Submitted by

**Harish Tata**

**Class ID: 25**

**Team 4**

# Objectives:
## Image Segmentation 
* Image Segmentation is done through Clustering
* Generate captions for your own dataset using the Show and Tellmodel
* Report your accuracy in BLEU measure

## Dataset
* "Google Conceptual Captions" data set.

# Image Segmentation Through Clustering
1. Clustering is the task of dividing the population (data points) into a number of groups, such that data points in the same groups are more similar to other data points in that same group than those in other groups. These groups are known as clusters.
1. One of the most commonly used clustering algorithms is k-means. Here, the k represents the number of clusters 

Process For Clustering
* First, randomly select k initial clusters
* Randomly assign each data point to any one of the k clusters
* Calculate the centers of these clusters
* Calculate the distance of all the points from the center of each cluster
* Depending on this distance, the points are reassigned to the nearest cluster
* Calculate the center of the newly formed clusters
* Finally, repeat steps (4), (5) and (6) until either the center of the clusters does not change or we reach the set number of iterations

Steps for clustering on Traffic Dataset
1. Parsing the image dataset and reading it.
1. It’s a 3-dimensional image of shape (X, Y, Z). For clustering the image using k-means, we first need to convert it into a 2-dimensional array whose shape will be (length*width, channels). In our example, this will be (X*Y, Z).
1. We can see that the image has been converted to a 2-dimensional array. Next, fit the k-means algorithm on this reshaped array and obtain the clusters. The cluster_centers_ function of k-means will return the cluster centers and labels_ function will give us the label for each pixel (it will tell us which pixel of the image belongs to which cluster).
1. I have chosen 8 clusters because it was fetching me the good results. Now, let’s bring back the clusters to their original shape, i.e. 3-dimensional image.

* **It can segment the objects in the image and give impressive results.**

### Limitation
* It looks at all the samples at every iteration, so the time taken is too high.

## Create your own Show and Tell Model using your dataset
### Extract Features
* First, give the images as "input" to the pre-trained model -"VGG MODEL" to get the image features out of it.
* We have removed the last layer for the extracting of the features not for the classification
* Store the image features and it is saved as "features.pkl"
Reference link:- https://machinelearningmastery.com/use-pre-trained-vgg-model-classify-objects-photographs/

### Code
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/Docs/extract_features.png)

### Output
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/Docs/extraxt_features_result.png)

### Preprocess the caption data
* First, take the input i.e caption.txt file. 
* Convert the text into lower and remove the punctuations

### Code
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/Docs/Preprocess_text.png)

* Save the image id and the description in a text file
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/Docs/save_description.png)

* Make two different text file for train and validation 
* The following sets are divided into 70:30 ratio.
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/Docs/train_validate_code.png)


## Training a Deep Learning Model
* Give the train images, output features.pkl file and description.txt as inputs for the model.
* Load the datasets load_set()(this is used for loading)
* Give the descriptions.txt to "load_clean_descriptions()" which parses and makes a dictionary of caption with a startseq and endseq.It is used as a signal i.e end of the process.

![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/Docs/load_descriptions.png)

* load_photo_features() will load the photo features and filter only what we needed
* to_lines() will convert the dictionary into a list of strings and create_tokenizer to fit a tokenizer.
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/Docs/load_photo_features.png)

* create_sequences() will transform the data into two input arrays.  
1. photo feature
1. encoded text
* The above output is sent for next word sequence.
* Input text is encoded as integers ad fed into word embedding layer. 
* The model gives the output i.e prediction as a probability distribution over other words.
* output data is encoded using one-hot.

![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/Docs/create_sequence.png)

## Model
* The feature extractor model needs input photo features of a vector of 4096 elements.
* The sequence processor model needs input sequences with a predefined length which is fed to the embedding layer and followed by an LSTM layer with 256 memory units.
* Both of the above models produce 256 element vector and 50% dropout to avoid overfitting.
* At last decoder, the model combines both using an addition operation and fed to a dense 256 neuron layer that can predict the entire output vocabulary for the next word.
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/Docs/Model1.png)

* Saving the best-trained model
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/Docs/Model3_saving.png)

### Output
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/Docs/model_result.png)

### Generate the captions
Give the description.txt and tokenizer.pkl as input for generating the caption for the image

### Code
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/Docs/generate_captions.png)

### Output
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/show_and_tell/testimages/1000.jpg)
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/show_and_tell/testimages/1001.jpg)
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/show_and_tell/testimages/1002.jpg)
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/show_and_tell/testimages/1003.jpg)
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/show_and_tell/testimages/1004.jpg)
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/show_and_tell/testimages/1005.jpg)
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/show_and_tell/testimages/1006.jpg)
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/show_and_tell/testimages/1007.jpg)
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/show_and_tell/testimages/1008.jpg)
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/show_and_tell/testimages/1009.jpg)

### Captions
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/Docs/Generated_Captions.png)

### Measure the accuracy of the generated captions in BLEU
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/Docs/BLEU_SCORE.png)

## Data Analytics based on Unsupervised Learning
* Text classification is done with the help of K-Means Clustering.
* Give the captions data as input to the k-means.
* The number of clusters = 5 is given to the code.
* The code will form 5 clusters on the caption data

* Test a caption to which cluster it belongs
### Code
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/Docs/unsupervised_learning_code.png)

### Output
### Clusters
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/Docs/cluster1.png)

### Prediction
![](https://github.com/htata31/CS5542_LAB25_3/blob/master/SourceCode/Docs/prediction_clustering.png)

REFERENCES
1. https://machinelearningmastery.com/use-pre-trained-vgg-model-classify-objects-photographs/
1. https://www.analyticsvidhya.com/blog/2019/04/introduction-image-segmentation-techniques-python/