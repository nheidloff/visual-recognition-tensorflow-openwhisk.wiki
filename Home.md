# Short Name

Visual Recognition with TensorFlow and Cloud Functions

# Short Description

This pattern describes how to recognize different flower types via an extended MobileNet TensorFlow model. The predictions are executed by TensorFlow running in an OpenWhisk function. The training is done on Kubernetes on the IBM Cloud.

# Offering Type

Cloud

# Introduction

This pattern describes how to recognize different flower types via an extended MobileNet TensorFlow model. The predictions are executed by TensorFlow running in an OpenWhisk function. The training is done on Kubernetes on the IBM Cloud.

# Author

By Niklas Heidloff and Ansgar Schmidt

# Code

https://github.com/IBM/visual-recognition-tensorflow-openwhisk/

# Demo

http://visual-recognition-tensorflow.mybluemix.net/

# Video

* https://www.youtube.com/watch?v=tgnXthkbT9o

# Overview

This project contains a sample application which uses an extended MobileNet TensorFlow model to recognize different flower types. The predictions are executed by TensorFlow running in an OpenWhisk function.

This project is an extension of the TensorFlow tutorial TensorFlow for Poets which describes how to retrain MobileNet's final layer of a neural network for new categories.

When the reader has completed this journey, they will understand how to:

* crate a TensorFlow model
* deploy Docker images
* create Cloud Functions
* launch a simple Cloud Foundry web app

# Flow

![](https://github.com/IBM/visual-recognition-tensorflow-openwhisk/doc/source/images/architecture.png)

1. Images are read from object storage to train TensorFlow
2. Models are stored back in object storage
3. A second classifer image reads model from object storage
4. user uploads an image to the web app for classification
5. image converted to base64
6. API action invokes the classifier action
7. classification result returned as JSON
8. prediction shown to user through UI

# Included components

* [Cloud Object Storage](https://console.bluemix.net/catalog/services/object-storage): Build and deliver cost effective apps and services with high reliability and fast speed to market in an unstructured cloud data store.
* [IBM Cloud Container Service](https://console.bluemix.net/docs/containers/container_index.html): IBM Bluemix Container Service manages highly available apps inside Docker containers and Kubernetes clusters on the IBM Cloud.
* [OpenWhisk](https://console.ng.bluemix.net/openwhisk): Execute code on demand in a highly scalable, serverless environment.
* [Tensorflow](https://www.tensorflow.org/): An open source software library for numerical computation using data flow graphs.

# Featured technologies

* [Cloud](https://www.ibm.com/developerworks/learn/cloud/): Accessing computer and information technology resources through the Internet.
* [Serverless](https://www.ibm.com/cloud-computing/bluemix/openwhisk): An event-action platform that allows you to execute code in response to an event.

# Blog

## Blog Title

Sample Application how to use TensorFlow in OpenWhisk

## Blog Author

Niklas Heidloff

## Blog Content

http://heidloff.net/article/visual-recognition-tensorflow

# Links

* [TensorFlow for Poets](https://codelabs.developers.google.com/codelabs/tensorflow-for-poets/#0): How to run TensorFlow on a single machine, and train a simple classifier to classify images of flowers.
* [IBM adds support for Google’s Tensorflow to its PowerAI machine learning framework](https://techcrunch.com/2017/01/26/ibm-adds-support-for-googles-tensorflow-to-its-powerai-deep-learning-framework/): TechCrunch blog post
* [Getting started with TensorFlow](https://www.ibm.com/developerworks/library/cc-get-started-tensorflow/): This tutorial provides an overview of the TensorFlow system, including the framework's benefits, supported platforms, installation considerations, and supported languages and bindings.
* [Serving deep learning models in a serverless platform](https://arxiv.org/pdf/1710.08460.pdf):  A scientific paper that evaluates  the  suitability  of  a  serverless  computing  environment for the inferencing  of large neural network models.
