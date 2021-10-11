**How to ingest and process data using DeepLynx**  
  
This guide assumes you have:
1. Created a container 
2. Upload or created your own ontology.
3. Set up the Metatypes, Metatype Keys, and Metatype Relationships. This guide also assumes basic knowledge of HTTP and REST APIs and that the user has access to the schema of the DeepLynx database.  
  
Note on naming conventions: DeepLynx stores the names for metatypes, metatype relationships, and relationship pairs directly as submitted via an ontology. However, underscores are used to replace spaces in the property names of metatype keys to create snake case (e.g. `manufacturer_name`). If you are defining the data structure of an application, it may be useful to keep in mind that the properties of nodes and edges will be returned in this format.  
  
### 1. Create a Data Source

In order to process data, you must first tell DeepLynx where and how to retrieve that data. Creating a Data Source instructs DeepLynx where and how to retrieve the data, keeps data separate from other ingestion sources, and allows for mapping specific to that Data Source. Data Sources are kept in the “data_sources” table.


![image](uploads/c6770cdbe4c60083dcfe8ca84422b3ea/image.png)


In order to create a Data Source, you must POST information to the `containers/:id/import/datasources` endpoint. Each method below will contain a sample payload. API documentation included in the project also contains sample payloads.

There are four Data Sources available at time of writing: Standard, HTTP Poller, Jazz, and Aveva.


![image](uploads/8f5759bab8e56991424ca76ac7a6e80d/image.png)


**Standard**: This data source allows a user to upload JSON metadata directly to DeepLynx. After data source creation you can use the endpoint containers/:id/import/datasources/:id/imports to upload data. This adapter expects data to be an array of JSON objects, a JSON file, or a .csv file.

Here is an example: 


![image](uploads/ccca2359efd221534ea79778a54d79cb/image.png)

```
{
    "adapter_type":"manual",
    "name": "Testing",
    "active": true,
}
```

![image](uploads/e56d636ac4ac833e8c2d6d48189a90a0/image.png)


**HTTP Poller**: This Data Source allows the user to specify an HTTP endpoint and any authentication method needed to access it (currently Basic Authentication and Bearer Token methods supported). The HTTP data source, once created, will poll the provided HTTP endpoint at a configured interval, with each poll including a query parameter stating the last time a successful poll was executed.  HTTP expects that the response payload be an array of JSON objects. 
Here is an example:
```
{
    "name": "Test HTTP Source",
    "adapter_type":"http",
    "active": true,
    "data_format": "json",
    "config": {
        "endpoint":"",
        "auth_method":"basic",
        "username": "test",
        "password": "test",
        "data_type": "json" // or "csv"
    }
}
```

### 2. Allow Data Source to import data or upload manually.
A Standard data Source, you must use the appropriate endpoint to upload your data into DeepLynx.

In the case of the HTTP Data Source, you need only wait for the system to automatically poll the configured endpoint and load the data. 

Once data has been uploaded it is stored as an Import in the “imports” table. 

Each Import contains the data, status, and data source that data belongs to. Data is stored in a column prefixed by the data type – e.g. json_data or csv_data. 

Once an Import has been created and the data stored, automated processes will parse the original data payload into individual data chunks. Each chunk is stored in the “data_staging” table as a JSON object. In order to process non-JSON data, a processor should be created that is called when an Import is converted from single record to data chunks and inserted into “data_staging”. 

Currently, only the JSON processor is active. It will automatically, using database triggers and cron jobs, take and chunk the data from an Import into data_staging.


### 3.Create Type Mapping Transformations

For the chunked data to be inserted into DeepLynx, the system must know how to store it. Because DeepLynx stores data in a structured ontology, you must tell DeepLynx how your data maps to its known Metatypes, their keys, and Metatype Relationships along with their keys. Think of Type Mapping as teaching DeepLynx how to interpret and store your data using its known types.


#### Data Prepared for Type Mapping
It is important to understand how DeepLynx prepares your data for type mapping, and the extent it goes to simplify your data. Currently DeepLynx will accept either a csv, or an array of JSON objects (see Data Ingestion). DeepLynx will then break down that data from those formats into individual records (e.g individual JSON objects or individual rows of your .csv document). It is those individual records which will then be assigned type mappings. DeepLynx does not attempt to flatten your data. (Chris: should we be attempting to do that?)
For example – given this data, can you tell how many objects will be created for DeepLynx to map?
```
[
    "11": [
        {
            "format": "Text",
            "core": "_-K3bwTYYEeqPqJ6cXaaMqA",
            "bookorder": 1,
            "section": "1",
            "about": "https://localhost:9443/rm/resources/_-I4ewDYYEeqPqJ6cXaaMqA",
            "title": "Edited Introductions",
            "id": 258
        },
        {
            "format": "Text",
            "core": "_-KSM8DYYEeqPqJ6cXaaMqA",
            "bookorder": 2,
            "section": "1.1",
            "about": "https://localhost:9443/rm/resources/_-I4ewTYYEeqPqJ6cXaaMqA",
            "title": "Purpose",
            "id": 169
        },
    "17": [
        {
            "format": "Text",
            "core": "_-K3bwTYYEeqPqJ6cXaaMqA",
            "bookorder": 1,
            "section": "1",
            "about": "https://localhost:9443/rm/resources/_-I4ewDYYEeqPqJ6cXaaMqA",
            "title": "Edited Introductions",
            "id": 258
        },
        {
            "format": "Text",
            "core": "_-KSM8DYYEeqPqJ6cXaaMqA",
            "bookorder": 2,
            "section": "1.1",
            "about": "https://localhost:9443/rm/resources/_-I4ewTYYEeqPqJ6cXaaMqA",
            "title": "Purpose",
            "id": 169
        }
]
```

The correct answer is two objects, who’s primary keys are “11” and “17”.  If this is not desired behavior, and instead you wish DeepLynx to work with the objects contained within the “11” and “17” arrays of the object, you might want to rethink how your present that data to DeepLynx - such as adding a new field to each object which refers to that value and flattening your data. 

Here is another set of data – how many objects do you think will be created for DeepLynx to map?
```
[
    {
        "Id": 0,
        "FullId": "=2013286748/3",
        "Name": "/AREA01_CABLE",
        "Type": "GPSET",
        "Operation": "CREATE",
        "ParentId": "=2013286748/1",
        "Transmitted": false,
        "ExportID": 11,
        "Attributes": null,
        "RawAttributes": {
            "NAME": "/AREA01_CABLE",
            "TYPE": "GPSET",
            "LOCK": false,
            "OWNER": "/ALL_AREA01",
            "DESC": "",
            "FUNC": "",
            "SCOSEL": " ALL ZONE WITH ( ATTRIB DESC OF ZONE  EQ 'AREA01CABLE' )",
            ":ACCEPT2D3DDIFFERENCE": false,
            ":MATCHINGENABLED": true,
            ":AVINT_UPDATE_DATE": "",
            ":AVINT_COMMENTS": "",
            ":AVINT_UPDATE_USER": ""
        }
    },
    {
        "Id": 0,
        "FullId": "=2013286748/4",
        "Name": "/AREA01_CIVIL",
        "Type": "GPSET",
        "Operation": "CREATE",
        "ParentId": "=2013286748/1",
        "Transmitted": false,
        "ExportID": 11,
        "Attributes": null,
        "RawAttributes": {
            "NAME": "/AREA01_CIVIL",
            "TYPE": "GPSET",
            "LOCK": false,
            "OWNER": "/ALL_AREA01",
            "DESC": "",
            "FUNC": "",
            "SCOSEL": " ALL ZONE WITH ( ATTRIB DESC OF ZONE  EQ 'AREA01CIVIL' )",
            ":ACCEPT2D3DDIFFERENCE": false,
            ":MATCHINGENABLED": true,
            ":AVINT_UPDATE_DATE": "",
            ":AVINT_COMMENTS": "",
            ":AVINT_UPDATE_USER": ""
        }
    }
```

The correct answer is two objects.

#### Type Mapping and Transformations
The Type Mapping record and Transformation records are the workhorses of the type mapping system. 


**Type Mapping:** A Type Mapping contains information as to which container and data source the type mapping belongs, a shape hash which is used to determine which objects to apply the type mapping to, and information denoting status.


**Transformation:**  A Transformation belongs to a Type Mapping, and a Type Mapping can have as many Transformations as it wants. These are the individual actions that DeepLynx should perform on an object matching a certain Type Mapping. Transformations are applied to an object to produce either a node or edge record, ready to be inserted into the DeepLynx database.


To learn how these two work together, let us look at what happens once DeepLynx has accepted and split your data payload up into individual objects it then attempts to process them. The process loop is as follows (see Diagram 1 as well):

1.	Shape of the object calculated – DeepLynx will compile and hash the “shape” of your object. It does this be compiling all the property keys (including nested keys) and their types into a string, and then hashing it. This give us a unique string identifier for the “shape” of your object. In the example right above, DeepLynx would create a “shape hash” for each of those objects. 
2.	Type Mapping record assigned or created – Armed with the shape hash from the previous step, DeepLynx will then attempt to find a Type Mapping record with a matching shape hash. If none exists, a new Type Mapping (sans any Transformations) will be created.
3.	Assigned Type Mapping’s Transformations run – Once a Type Mapping record has been found matching the shape of the data, its Transformations are performed on that data. At the end of each Transformation a new node or edge should be generated for insertion into the DeepLynx database.


#### How Transformations work


At its core, a Transformation is a set of conditions and actions to be performed if those conditions evaluate to be true. Conditions can be along the lines of “if this key exists” or “if the wheels key equals 2” and are evaluated against the object the Transformation will be running against. If any of the conditions of a Transformation evaluate to false, then the transformation is aborted.


Once the conditions are evaluated, and are true, the Transformation is then run against the object. A Transformation consists of whether or not the result should be a node or edge (Metatype or Metatype Relationship) and how to build the properties of that node/edge by mapping keys from the original payload to the new node/edge. There is also a section that will determine what action to take if the node/edge you’re attempting to insert already exists.


A Type Mapping can have multiple Transformations, meaning you could potentially end up with multiple node/edge insertions from a single original data object.



### 4.Data is transformed and inserted into DeepLynx

For an Import’s data to be inserted into DeepLynx, each data chunk must be associated with a Type Mapping created above. Type Mappings are constantly being applied to matching data automatically, and requires no user intervention apart from teaching the system through creation of new Type Mapping Transformations. Once an Import’s data is completely mapped, the transformation and insertion process will begin automatically.
