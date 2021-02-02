# Azure Machine Learning

Azure Machine Learning (AML) is a cloud-based environment you can use to train, deploy, automate, manage, and track ML models. The environment offers integration with auto-scaling compute clusters, Jupyter notebooks, your favourite frameworks like Scikit-learn, XGBoost, PyTorch, TensorFlow etc. It has a variety of services built-in from drag-and-drop user interfaces over AutoML to MLOps functionalities. Read more about at [docs.microsoft.com](https://docs.microsoft.com/en-us/azure/machine-learning/overview-what-is-azure-ml) and try it first hand in a free, sandboxed learning environment at [Microsoft Learn](https://docs.microsoft.com/en-us/learn/paths/build-ai-solutions-with-azure-ml-service/).

The following is a technical description of how to set up an opendatacube/cube-in-a-box environment in AML. 

# Overview

The cube-in-a-box is a handy dockerized setup that provides you with a ready to go environment. Running this in AML requires a few manual steps, that install and set up all components separately.

1. Log into Azure and create a resource group
1. Create the PostGIS DB as Azure Container Instance
1. Create an AML workspace
1. Create an AML VM and install the opendatacube libraries.
1. Index the data-sets

# Log into Azure and create a resource group
# Create the PostGIS DB as Azure Container Instance
# Create an AML workspace
# Create an AML VM and install the opendatacube libraries.
# Index the data-sets
# Test the setup