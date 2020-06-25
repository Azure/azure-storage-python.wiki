Welcome to the azure-storage-python wiki!

Our documentation is at [http://azure-storage.readthedocs.org](http://azure-storage.readthedocs.org).  

# Frequently Encountered Problem: **No module named 'azure.storage.blob'**
* If you want to do from azure.storage.blob import **BlobServiceClient**, **BlobClient**, **ContainerClient**, that means **YOU ARE IN A WRONG REPO!** [Here's the correct repo](https://github.com/Azure/azure-sdk-for-python/tree/master/sdk/storage/azure-storage-blob) you are looking for! 

* If you want to do from azure.storage.blob import **BlockBlobService**, then please make sure the azure-storage-blob version you installed is **<=2.1.0**. (You are highly recommended to use azure-storage-blob>=12.0.0 instead of <=2.1.0)

* To resolve the problem, please **create a new virtual environment** and do **pip install azure-storage-blob==<version you want to install, it could be any version <=2.1.0 or >=12.0.0>**(don't do anything else)

# **NEWS!! azure-storage-blob version 12.0.0 is GA now!**  
[v12.0.0 Source code link](https://github.com/Azure/azure-sdk-for-python/tree/master/sdk/storage/azure-storage-blob/azure/storage/blob)  
[v12.0.0 API reference documentation](https://aka.ms/azsdk-python-storage-blob-ref)  
[v12.0.0 Package (PyPI)](https://pypi.org/project/azure-storage-blob/)  
Note: the current repo is for azure-storage-blob<=2.1.0, upgrading to v12.0.0 could break you current code. [Link for breaking change details](https://github.com/Azure/azure-sdk-for-python/blob/f720fd6535a9370dd51453d37bf99dc8b34889a5/sdk/storage/azure-storage-blob/HISTORY.md#version-1200b1).