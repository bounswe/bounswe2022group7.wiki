# About the Web Annotation Data Model

## Introduction

Annotating is the act of creating associations between distinct pieces of information. Comments about shared photos or videos, reviews of products, or even social network mentions of web resources could all be considered as annotations. 

The Web Annotation Data Model provides framework for expressing annotations such that they can easily be shared between platforms, with sufficient richness of expression to satisfy complex requirements while remaining simple enough to also allow for the most common use cases, such as attaching a piece of text to a single web resource.

An annotation is considered to be a set of connected resources, mainly including a body and target.

![intro](https://user-images.githubusercontent.com/56476673/162737781-df2f151d-a032-4021-9117-957b130f9ba8.png)

Every Annotation itself is an object on the Web that can also be annotated, shared and stored separately from the content that is being annotated. The Body is the content that is "about" the Target. Annotations, Bodies and Targets may have relationships themselves, typically including creation and descriptive information.
 
## Serialization of the Model

[JSON-LD 1.1](https://www.w3.org/TR/json-ld/) is used for the serialization of the model. JSON-LD 1.1 is a JSON-based serialization for linked data.

A basic model example following this serialization can be seen below:
![basic](https://user-images.githubusercontent.com/56476673/162740040-759fd716-dd22-47ab-bd88-3ef2676de64e.png)

## Some Web Annotation Principles

* An Annotation is a rooted, directed graph that represents a relationship between resources.
* There are two primary types of resource that participate in this relationship, Bodies and Targets.
* Annotations have 0 or more Bodies.
* Annotations have 1 or more Targets.
* The content of the Body resources is related to the content of the Target resources.
* Annotations, Bodies and Targets may have their own properties and relationships.

# Possible Use Cases in Our Project
## Bookmarking Content

## Clarifying Content on the Platform

### Text Annotation

### Image Annotation