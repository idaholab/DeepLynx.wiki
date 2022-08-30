**How to ingest and process data using DeepLynx**  
  
This guide assumes you have:
1. Created a container 
2. Upload or created your own ontology.
3. Set up the Metatypes, Metatype Keys, and Metatype Relationships. This guide also assumes basic knowledge of HTTP and REST APIs and that the user has access to the schema of the DeepLynx database.  
  
Note on naming conventions: DeepLynx stores the names for metatypes, metatype relationships, and relationship pairs directly as submitted via an ontology. However, underscores are used to replace spaces in the property names of metatype keys to create snake case (e.g. `manufacturer_name`). If you are defining the data structure of an application, it may be useful to keep in mind that the properties of nodes and edges will be returned in this format.  
  
### Create a Data Source

In order to process data, you must first tell DeepLynx where and how to retrieve that data. Creating a Data Source instructs DeepLynx where and how to retrieve the data, keeps data separate from other ingestion sources, and allows for mapping specific to that Data Source. Data Sources can be found in the "Data" section of the Admin Webapp.


![image](uploads/c6770cdbe4c60083dcfe8ca84422b3ea/image.png)


In order to create a Data Source, you must POST information to the `containers/:id/import/datasources` endpoint. Each method below will contain a sample payload. API documentation included in the project also contains sample payloads.

There are five Data Sources available at time of writing: Standard, HTTP Poller, Jazz, Aveva, and Timeseries. This article covers the creation of Standard, HTTP and Aveva data sources. For more information on Jazz data sources, click [here](Jazz-Data-Source). For more information on Timeseries data sources, click [here](Timeseries-Data-Sources).


![image](uploads/8f5759bab8e56991424ca76ac7a6e80d/image.png)


**Standard**: This data source allows a user to upload JSON metadata directly to DeepLynx. After data source creation you can use the endpoint `containers/:container_id/import/datasources/:source_id/imports` to upload data. This adapter expects data to be an array of JSON objects, a JSON file, or a .csv file.

Here is an example of creating a standard data source: 

![image](uploads/ccca2359efd221534ea79778a54d79cb/image.png)

```
{
    "adapter_type":"standard",
    "name": "Testing",
    "active": true,
}
```

![image](uploads/e56d636ac4ac833e8c2d6d48189a90a0/image.png)


**HTTP Poller**: This Data Source allows the user to specify an HTTP endpoint and any authentication method needed to access it (currently Basic Authentication and Bearer Token methods are supported). The HTTP data source, once created, will poll the provided HTTP endpoint at a configured interval, with each poll including a query parameter stating the last time a successful poll was executed.  HTTP expects that the response payload be an array of JSON objects. 

Here is an example:
```
{
    "name": "Test HTTP Source",
    "adapter_type":"http",
    "active": true,
    "data_format": "json",
    "config": {
        "endpoint":"<your endpoint>",
        "auth_method":"basic",
        "username": "test",
        "password": "test",
        "data_type": "json" // or "csv"
    }
}
```

![image](uploads/965b47676cf5899c389e5b916465b5ab/image.png)