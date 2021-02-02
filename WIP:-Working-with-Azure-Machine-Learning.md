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

The following assumes that you have the Azure CLI installed and are working in a bash environment. 

First, make sure you are logged in

    az login

If needed list the subscriptions available and select the one of interest:

    az account list --output table
    az account set --subscription "My Subscription"


Next, create a resource group, which acts as a convenient container for all created resources. Note that we assign a partially random name for the readgroup `RG` here and that the location `LOC` is hardcoded. See `account list-locations --output table` for a list of available locations and pick the one closest to you.

    RG=bushfire-challenge-${RANDOM}
    LOC=southeastasia;
    az group create --name $RG --location $LOC
    echo "Created resource group $RG in $LOC"

# Create the PostGIS DB as Azure Container Instance


    GISDBNAME=postgis-${RANDOM}
    az container create --resource-group $RG --name $GISDBNAME \
      --image kartoza/postgis:11.0-2.5 \
      --dns-name-label $GISDBNAME \
      --ports 5432  \
      --environment-variables POSTGRES_DB=opendatacube \
        POSTGRES_PASSWORD=opendatacubepassword \
        POSTGRES_USER=opendatacube
    DB_HOSTNAME="${GISDBNAME}.${LOC}.azurecontainer.io"
    echo "Created GIS DB instance ${DB_HOSTNAME}"

Note, the POSTGRES environment variables below are set as in `https://github.com/opendatacube/cube-in-a-box/blob/master/docker-compose.yml`. 

**WARNING**: there is no extra security built in here. Ideally the GIS DB should be deployed in the same vnet as AML (possibly running on Kubernetes rather than ACI)




# Create an AML workspace
# Create an AML VM and install the opendatacube libraries.
# Index the data-sets
# Test the setup