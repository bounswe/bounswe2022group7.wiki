# About the Web Annotation Data Model

## Introduction

Annotating is the act of creating associations between distinct pieces of information. Comments about shared photos or videos, reviews of products, or even social network mentions of web resources could all be considered as annotations. 

The Web Annotation Data Model provides framework for expressing annotations such that they can easily be shared between platforms, with sufficient richness of expression to satisfy complex requirements while remaining simple enough to also allow for the most common use cases, such as attaching a piece of text to a single web resource.

An annotation is considered to be a set of connected resources, mainly including a body and target.

<img src="https://user-images.githubusercontent.com/56476673/162737781-df2f151d-a032-4021-9117-957b130f9ba8.png" width="800">

Every Annotation itself is an object on the Web that can also be annotated, shared and stored separately from the content that is being annotated. The Body is the content that is "about" the Target. Annotations, Bodies and Targets may have relationships themselves, typically including creation and descriptive information.
 
## Serialization of the Model

[JSON-LD 1.1](https://www.w3.org/TR/json-ld/) is used for the serialization of the model. JSON-LD 1.1 is a JSON-based serialization for linked data.

A basic model example following this serialization can be seen below:

<img src="https://user-images.githubusercontent.com/56476673/162740040-759fd716-dd22-47ab-bd88-3ef2676de64e.png" width="800">


## Some Web Annotation Principles

* An Annotation is a rooted, directed graph that represents a relationship between resources.
* There are two primary types of resource that participate in this relationship, Bodies and Targets.
* Annotations have 0 or more Bodies.
* Annotations have 1 or more Targets.
* The content of the Body resources is related to the content of the Target resources.
* Annotations, Bodies and Targets may have their own properties and relationships.

# Possible Use Cases in Our Project

## Clarifying Content on the Platform

### Text Annotation

The text annotation can be used for commenting in our application. Also, we can have details about the textual body such as the language of the comment etc. In addition to that, a user should also be able to add textual annotations to the content on the platform.

A use case and an example is given below about this point:

<img src="https://user-images.githubusercontent.com/56476673/162743167-1deaedee-168e-43fb-80c3-ed2f73f306d1.png" width="800">

<img src="https://user-images.githubusercontent.com/56476673/162743121-b037be22-4799-4843-9b55-6fb5e78d88d6.png" width="800">


### Image Annotation

These pieces of information can be useful as to using external web resources:

<img src="https://user-images.githubusercontent.com/56476673/162742518-aef9e74c-55fe-4f5c-82da-3db978d81f30.png" width="800">

<img src="https://user-images.githubusercontent.com/56476673/162742512-3c6b6021-7143-4b1d-980a-2fd9808cedba.png" width="800">

Also, we can use typing of Body and Target that demonstrates the kind of the annotation that the user made. As written in the project description, the user shall be able to make both textual and image annotations.

<img src="https://user-images.githubusercontent.com/56476673/162744071-cddded66-6d3e-47f6-aad2-20f1bd033f4b.png" width="800">

<img src="https://user-images.githubusercontent.com/56476673/162744062-c501bcc9-e2ec-40c0-b8db-1c32a555950a.png" width="800">


## Bookmarking Content

The annotation model that we shall use for the bookmarking function in our platform might be similar to the one that is shared in the example below:

<img src="https://user-images.githubusercontent.com/56476673/162745602-1ed84d5c-c544-4bf4-8f98-cad4caa2c7e7.png" width="800">

<img src="https://user-images.githubusercontent.com/56476673/162745594-dcc4c4e7-1351-4c13-acd6-697359e8a0bb.png" width="800">


# References 

This research report is highly dependent on the [Web Annotation Data Model documentation of W3C](https://www.w3.org/TR/annotation-model/#annotations). 

Other resources that I am inspired by while writing this report include:

* [An informative tutorial about annotations and publishing standards](https://www.youtube.com/watch?v=78bDGBj7-xQ)

  A video tutorial by Timothy Cole at University of Illinois at Urbana-Champaign, during Coalition for Networked Information (CNI) Fall 2017 Membership Meeting.

* Some presentations from W3C Web Annotations Workshop
   * [Web Annotation Architecture and Scope ~ Jake Hartnell @ W3C Web Annotations Workshop](https://www.youtube.com/watch?v=MKN89xPVsi4)
   * [Annotation on the Web ~ Nick Stenning @ W3C Web Annotations Workshop](https://www.youtube.com/watch?v=o1cKHl1J3EQ)
   * [Web Annotations and Elephants ~ Doug Schepers @ W3C Web Annotations Workshop](https://www.youtube.com/watch?v=5BT0ExAdxjI)