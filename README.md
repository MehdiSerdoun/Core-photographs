# Automated classification of drill-core photographs: a complete workflow for weakly supervised training
This software code is associated with the article "Automated classification of drill-core photographs: a complete workflow for weakly supervised training" submitted to Computers and Geosciences. It contains the following code snippets:

- Feature extraction: a code snippet taking a numpy array of sliced images as input and computing color and texture descriptors for further analysis.
- Clustering: a code snippet taking sliced images and images descriptors as input and allowing for classifying these images through visual inspection of clusters retrieved using self-organizing maps (SOM). Clusters are computed using images descriptors, their associated labels are then attributed to sliced images for learning.
- Learning: a code snipper taking a partially labeled datasets of sliced images as input for supervised learning using Convolutional Neural Networks (CNN). It is also possible to make use of the unlabeled data in a semi-supervised way using the Mean Teacher architecture proposed by Tarvainen et al. (2017).

The data set used in the associated article is provided to run the code (little_images.npz) as a compressed numpy array. Other images data sets can be imported by the user. 
