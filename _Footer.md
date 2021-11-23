# Image Segmentation

## **Introduction**

It is the process of dividing an image into different regions based on the characteristics of pixels to identify objects or boundaries to simplify an image and more efficiently analyse it.
Segmentation of an image extracts the objects which the user require. It is used to classify image pixel. The object is extracted to perform further analysis on the object. For example, white blood cells can be isolated from the blood flow by segmentation mechanism.
Other use case is that it is used to reduce the memory required by performance limited devices. That is they can produce only limited number of colours. 


## **Solution**

With the help of segmentation of image, the required object from the image is isolated. That helps in many medical applications to aid radiologist (Computer Aided diagnosis, CAD). 
Using K-means clustering which is a distance-based model. In this, the similar data points are clubbed together in a group such that data points of different groups have different characteristics. These groups are clusters.
Using GMM, It is a distribution-based model. Here, we use gaussian distribution and each of these distributions represent a cluster. GMM groups data points belonging to same distribution. Basically, using gaussian function, we get probability of each of these data points to belong to these distributions.

## References

* Bishop, C. (2006). Pattern Recognition and Machine Learning. Springer.
* https://ai.stanford.edu/~syyeung/cvweb/tutorial3.html
* https://opencv24-python-tutorials.readthedocs.io
* https://towardsdatascience.com/machine-learning-algorithms-part-9-k-means-example-in-python-f2ad05ed5203



