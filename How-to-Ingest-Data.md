How to ingest and process data using Deep Lynx
April 2020
Note: This guide assumes you know how to create a container and upload or create your own ontology using Metatypes, Metatype Keys, and Metatype Relationships. This guide also assumes basic knowledge of HTTP and REST APIs and that the user has access to the schema of the Deep Lynx database.

### 1. Create a Data Source

In order to process data, you must first tell Deep Lynx where and how to retrieve that data. Creating a Data Source instructs Deep Lynx where and how to retrieve the data, keeps data separate from other ingestion sources, and allows for mapping specific to that Data Source. Data Sources are kept in the “data_sources” table.
In order to create a Data Source, you must POST information to the `containers/:id/import/datasources` endpoint. Each method below will contain a sample payload. API documentation included in the project also contains sample payloads.

There are only two Data Sources available at time of writing: Manual and HTTP.

**HTTP**: This Data Source allows the user to specify an HTTP endpoint and any authentication method needed to access it (currently Basic Authentication and Bearer Token methods supported). The HTTP data source, once created, will poll the provided HTTP endpoint at a configured interval, with each poll including a query parameter stating the last time a successful poll was executed.  HTTP expects that the response payload be an array of JSON objects. 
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
        "password": "test"
    }
}
```

**Manual**: This data source allows a user to upload JSON metadata directly to Deep Lynx. After data source creation you can use the endpoint containers/:id/import/datasources/:id/imports to upload data. This adapter expects data to be an array of JSON objects.

Here is an example: 
```
{
    "adapter_type":"manual",
    "name": "Testing",
    "active": true,
}
```

### 2. Allow Data Source to import data or upload manually.

Now that a Data Source has been created, you can upload data into Deep Lynx. In the case of the HTTP Data Source, you need only wait for the system to automatically poll the configured endpoint and load the data. In the case of a manual Data Source, you must use the appropriate endpoint to upload your data into Deep Lynx.

Once data has been uploaded it is stored as an Import in the “imports” table. Each Import contains the data, status, and data source that data belongs to. Data is stored in a column prefixed by the data type – e.g. json_data or csv_data. 

Once an Import has been created and the data stored, automated processes will parse the original data payload into individual data chunks. Each chunk is stored in the “data_staging” table as a JSON object. In order to process non-JSON data, a processor should be created that is called when an Import is converted from single record to data chunks and inserted into “data_staging”. 

Currently, only the JSON processor is active. It will automatically, using database triggers and cron jobs, take and chunk the data from an Import into data_staging.


### 3.Create Type Mappings

For the chunked data to be inserted into Deep Lynx, the system must know how to store it. Because Deep Lynx stores data in a structured ontology, you must tell Deep Lynx how your data maps to its known Metatypes, their keys, and Metatype Relationships along with their keys. Think of Type Mapping as teaching Deep Lynx how to interpret and store your data using its known types.

Given the following payload from your Data Source (parsed from an import and stored in data_staging):
```
{
    "RAD": 0.1,
    "COLOR": "blue",
    "TYPE": "EQUIP",
    "TEST": "TEST",
    "ITEM_ID": "123"
}
```

 You might create a Type Mapping (by POSTing this information to the proper endpoint) that looks like this:
```
{
    type_key: "TYPE", // indicates what key contains the type name
    type_value: "EQUIP", // the type name to match
    unique_identifier_key: "ITEM_ID", // the payloads unique id
    metatype_id: // known type ID 
    keys: [
        {
            key: "RAD",
            metatype_key_id: // known type key id
        },
        {
            key: "COLOR",
            metatype_key_id: // known type key id
        }
    ],
    example_payload: // the payload above
    ignored keys: []
}
```

Relationships between data might look like the following.
This payload indicates that this is both data and relationship – with PARENT_ID indicating a unique identifier for the parent piece of data.
```
{
    "RAD": 0.1,
    "COLOR": "blue",
    "TYPE": "CONNECTION",
    "TEST": "TEST",
    "ITEM_ID": "12346",
    "PARENT_ID": "123",
}
```

A type mapping for this might look like:
```
{
    type_key: "TYPE",
    type_value: "PIPE",
    relationship_type_key: "TYPE",
    relationship_type_value: "CONNECTION",
    metatype_relationship_id: // Metatype Relationship ID
    origin_key: "PARENT_ID",
    destination_key: // would be this items's id since this is a Child/Parent relationship
    unique_identifier_key: "ITEM_ID",
    metatype_id: metatype2ID,
    keys: [
        {
            key: "RAD",
            metatype_key_id: // type key id
        },
        {
            key: "COLOR",
            metatype_key_id: // type key id
        }
    ],
    example_payload: // payload above
    ignored_keys: ["ITEM_ID", "TYPE"]
}
```

A Type Mapping accomplishes its goal by giving Deep Lynx a way to match the payload to an existing type, and to match that type’s properties to the payload properties. Type Mappings are complex and should be created with care.


### 4.Data is transformed and inserted into Deep Lynx

For an Import’s data to be inserted into Deep Lynx, each data chunk must be associated with a Type Mapping created above. Type Mappings are constantly being applied to matching data automatically, and requires no user intervention apart from teaching the system through creation of new Type Mappings. Once an Import’s data is completely mapped, the transformation and insertion process will begin automatically.

