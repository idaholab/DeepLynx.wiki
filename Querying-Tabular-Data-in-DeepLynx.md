# Querying Timeseries and Tabular Data in DeepLynx

DeepLynx's "Timeseries 2 (TS2)" feature was recently implemented in DeepLynx. TS2 allows users to upload and query tabular data. In the past, special data sources were required for DeepLynx to be able to ingest and process timeseries data within DeepLynx. There were several limitations to this approach, including a steep learning curve for creating these special data sources and difficulties related to large datasets- those with high dimensionality (lots of columns) and/or high volume (lots of rows). TS2 aims to solve both of these issues by providing **a simple means for uploading and querying files** as well as **querying files directly within object storage** which will cut down on latency and enable higher throughput for tabular querying and processing.

This wiki page aims to illustrate the process by which users can perform various actions using TS2, including **file uploads**, **schema description**, and **querying**. Currently there is no User Interface for TS2, but there are plans to include a TS2 UI as part of the new DeepLynx GUI in 2025. As such, this guide will use screenshots from a graphical API client to illustrate these processes.

### Storage Options

There are two storage options currently available in DeepLynx: `filesystem` and `azure_blob`. You can configure your storage type by adjusting the `FILE_STORAGE_METHOD` variable in your `.env` file.

Filesystem uses a directory on your local machine as your large object store for DeepLynx. By default, this directory is set to the `storage` directory in the DeepLynx codebase, which is ignored by git. You can change where your files are stored by adjusting the `FILESYSTEM_STORAGE_DIRECTORY` variable in your `.env` file.

Azure blob storage leverages Microsoft Azure's blob storage capabilities. If you wish to emulate Azure locally instead of using filesystem, you will need to do the following:
1. Download azurite docker image: `docker pull mcr.microsoft.com/azure-storage/azurite`
2. Run the container: `docker run -p 10000:10000 mcr.microsoft.com/azure-storage/azurite azurite-blob --blobHost 0.0.0.0 --blobPort 10000`
3. Azurite ships with a default connection string. Paste the following string into the `AZURE_BLOB_CONNECTION_STRING` variable in your `.env` file:
    - `"DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;BlobEndpoint=http://127.0.0.1:10000/devstoreaccount1;"`
4. By default, the Azure Blob "container name" is set to `deep-lynx`. If you for some reason wish to change this, you can do so by setting the `AZURE_BLOB_CONTAINER_NAME` variable in your `.env` file.

### File Upload

If you want to follow along with this tutorial, please download the attached files from this [zip file](https://github.com/idaholab/Deep-Lynx/issues/326):
- 1million.csv
    - this file contains a million rows and will be used to demonstrate data interpolation/data thinning. Being 1 million rows, it will also be used to illustrate TS2's performance with high-volume files.
- device_a_temperature.csv
    - this file contains timeseries data including a timestamp and temperature readings.
- device_b_humidity.csv
    - this file contains timeseries data including a timestamp and humidity readings. This file will be joined to the `device_a_temperature` file to demonstrate TS2's join capabilities.

In order to upload files to TS2, send a POST request to `{{baseUrl}}/containers/:container_id/import/datasources/:data_source_id/files/timeseries` with a multipart-form body to DeepLynx, like so:

![alt text](image-26.png)

Additionally, you can request a schema description as a part of the file upload by adding the query parameter `?describe=true` to the request. This will send a schema description request to DataFusion. To view the resulting schema description, see the next section.

### Schema Description

### Querying

### Downloading Results