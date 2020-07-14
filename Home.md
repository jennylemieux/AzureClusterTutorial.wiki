Welcome to Team College's Azure Cluster Tutorial.

## **Tutorial Introduction**

Curious about your customers?  Looking for a way to create sophisticated segments to help you to create more personalized experiences?  Microsoft Azure's Machine Learning Studio enables the end to end building, training, tuning, and deploying machine learning models.

This tutorial will show you how to use Microsoft Azure's ML studio to perform K-means clustering on a file of jewelry store customers to create segments based on Age, Income, Savings, and a SpendScore.

## **Tutorial Overview**

This tutorial describes how to use the K-Means Clustering module in Azure Machine Learning Studio (classic) to create an untrained K-means clustering model.

K-means is one of the simplest and the best known unsupervised learning algorithms, and can be used for a variety of machine learning tasks, such as detecting abnormal data, clustering of text documents, and analysis of a dataset prior to using other classification or regression methods. To create a clustering model, you add this module to your experiment, connect a dataset, and set parameters such as the number of clusters you expect, the distance metric to use in creating the clusters, and so forth.

After you have configured the module hyperparameters, connect the untrained model to the Train Clustering Model or the Sweep Clustering modules to train the model on the input data that you provide. Because the K-means algorithm is an unsupervised learning method, a label column is optional.
If your data includes a label, you can use the label values to guide selection of the clusters and optimize the model.
If your data has no label, the algorithm creates clusters representing possible categories, based solely on the data.

In this tutorial you will

## Preprocess data
Clean the dataset
Conduct data exploration and visualization
Understand feature correlation 

## Develop and Train a model
Build and train a K-means model with an arbitrary K
Use Sweep Clustering to find the best parameter for K

## Visualize your results
Vizualize your clusters
View the data

## Deploy the model


## **The Dataset**

The dataset is a simple set of 517 records that contain an Index, Age, Income, SpendingScore, and Savings amount.  There are a few pieces of missing data so that you can try out some cleaning techniques.

## **The Tutorial... Here we go!**
[PDF showing step by step instructions](https://github.com/jennylemieux/AzureClusterTutorial/issues/2)




     
 
