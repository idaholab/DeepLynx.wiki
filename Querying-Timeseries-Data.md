# DeepLynx Timeseries Data Storage and Querying Capability **LEGACY**

This article contains information referring to the legacy method of ingesting and querying timeseries data. While this option is still available, we **highly** recomend instead using the newer method [found here](Timeseries-Data-Sources).
## History and Reasoning

As of the 0.3.3-rc release, DeepLynx now has the capability to store and query timeseries data without having to first store that information on the graph. Prior to this release, time series data was handled a in the following ways, each considered suboptimal:

- **Storing each timeseries entry as a node on the graph:** Considering the amount of time series data there is per sensor, this quickly overwhelms the graph and had the potential to drastically increase latency when querying or manipulating the graph. Storing as nodes also did not maintain order- order would have to be artificially enforced by choosing a property of the timeseries data to sort on.
- **Storing timeseries data as files:** In this solution users would typically create a node with metadata about the series of measurements contained in a file or multiple files. They would then upload those files to DeepLynx's blob storage system and attach them to the relevant node. While this eliminated the problem of having an unwieldly number of nodes, hiding the files in blobs meant that DeepLynx lacked the capability to query parts of the data not contained or covered in the metadata stored earlier. This method also necessitated the user downloading the data and using a third-party program to display it.

To improve on the existing solutions, the following feature set was adopted as a target for DeepLynx timeseries data storage and querying capabilities.

- Timeseries data must follow the same data ingestion route as before
- Timeseries data must be mapped to a timeseries specific database table prior to storage
- Users must be able to query timeseries data quickly and without having to first download or leave DeepLynx
- Users must be able to perform simple filtering and ordering on their timeseries data
- Support for managing terabytes of timeseries data

We're happy to note that the 0.3.3-rc release has met these goals.

## How Timeseries Storage Works

While the initial data ingestion route remains the same for timeseries data (either POSTing to the manual import endpoint or setting up a polling HTTP Data Source) type mapping, storage, and querying timeseries data is considerably different than working with data on the graph. To facilitate understanding we've included a brief diagram outlining the basic flow of timeseries data ingestion and management.

![image](uploads/b48a367d352b42368edc896c44662724/image.png)

The following list below corresponds to the same numbers in the diagram above, with each giving more information or diving more deeply into the step illustrated.

1. Timeseries data can either be POSTed to the manual data import endpoint, or a HTTP polling Data Source can be created. Data must follow all previous rules of these functions – namely the data must be formatted as either an array of json objects, a .csv file or an .xml document. Each measurement must also contain an absolute timestamp – we cannot work with relative timestamps because DeepLynx has no easy way of dictating start and end times of timeseries data currently. We also highly recommend that along with the timeseries data, each entry contain some metadata about the timeseries data – such as sensor and facility ID, or other identifying information as to where this measurement came from. This data is needed to attach this timeseries data to a node that exists in the graph and was either created from this same data or created previously.
2. We highly recommend that you have a short data retention policy, as ingesting large amounts of data could grow your database size to an unexpected degree – staging data is not optimized for long term storage.
3. Like normal data, timeseries specific data must be mapped and transformations created and applied. However, unlike normal data, these mappings and transformations would not create nodes and edges on the graph – but insert formatted timeseries data into a user designed table. See the following section for information on how to map your data correctly.
4. See the following section for instructions and information on creating a timeseries specific transformation.
5. Once processed and transformed, timeseries data is stored in tables designed by the user via the GUI (see following section) and in tables specifically optimized for storing timeseries data.
6. Referring to step 1, DeepLynx will take user provided information and find the proper node in the graph to attach this timeseries data to. For example, if your graph was a digital representation of a powerplant you might have various nodes representing sensors or measurement devices. You can use this system to attach your timeseries data from said sensor to the proper node on the graph representing that same sensor.

## Mapping and Transformations for Timeseries Data

Like mappings and transformations for nodes and edges, you must first navigate to the Type Mapping section of DeepLynx. There you should see entries whose sample data matches the structure of the timeseries data you previously ingested

![image](uploads/6d88900c74dea43dab491230acd2d765/image.png)

Click the pencil to the side of the listed type mapping to open up the transformation listing and creation dialog box, like below.

![image](uploads/091bf67683b50892e5a55224c8dac3a2/image.png)

Click &quot;Create New Transformation&quot; and in the following screen name your transformation and select &quot;Time-series Data&quot; from the drop-down menu labeled &quot;Resulting Data Type&quot;.

![image](uploads/5fbb9fb2ebf53c7762387170eda1f33a/image.png)

Selecting this option will present you with the following new options.

![image](uploads/04bb7a8a138118731edd96d2479ba653/image.png)

The first four boxes are information regarding what node in the graph this data should be attached to. This allows you to select the Data Source the node originated from, its type, and you may either provide its original ID or select a key from your timeseries payload which represents the original ID of the node as it exists in you graph. **Note:** The ID does not refer to the DeepLynx internal ID assigned to the node, but to it&#39;s original ID you specified using the &quot;unique identifier&quot; field when creating the transformation which generated said node. If your node does not have an original ID, such as created manually, an upcoming patch to timeseries data will add a new field to this area of transformations allowing you to specify the internal DeepLynx ID instead of the original ID.

After you have specified the target node, it is time to design the database table your timeseries data will be stored in. This portion of the GUI is designed to reflect a literal database table which will be created after you save this transformation. **Note: you cannot edit this table after creation, only delete and recreate so be sure of your structure prior to saving.**

A timeseries table must have at least two columns, so click the &quot;Add Column&quot; button twice.

![image](uploads/256c568be877036a0fd029f6ddf4d81f/image.png)

You will notice that the first column&#39;s data type is selected for you and greyed out. For timeseries data to be stored and this table created, we must include a &quot;Primary timestamp&quot;. This is the absolute timestamp of your entry. When searching based on time, this is the field you would use to handle ranges. Name your column and select the key from the payload which contains your timestamp.

You will see there is an additional field for columns with the date type. This is the format column. You must tell DeepLynx how your time is formatted so that we can parse it correctly. If your timestamp is already in ISO format, you can safely ignore this. If it is not – you must provide a template string telling DeepLynx how your timestamp is formatted.

For example – the timestamp &quot;2022-03-30 08:39:40&quot; can be represented as &quot;yyyy-mm-dd hh:mm:ss&quot;. You can find more information on what consists of a valid time format string here - [https://date-fns.org/v2.28.0/docs/parse](https://date-fns.org/v2.28.0/docs/parse).

Now that you&#39;ve completed the primary timestamp field, you can add as many additional columns to your table as you&#39;d like. For each column you must specify a unique name, a data type, and which key from the payload contains the value you wish to be mapped to that column.

![image](uploads/9c094d9b6d6e5843bfc512f3bc6b3a86/image.png)

Once you&#39;ve completed your table design, you may also add conditions and change configuration options – each of these functions identically to transformations that produce edges or nodes and are completely optional.

Once you&#39;ve saved your transformation and enabled your type mapping, retained data and new data flowing to your data source should be mapped and sent into the proper timeseries table.

## Querying Timeseries Data

### Via the UI

Basic query functionality has been provided via the Admin Web App for querying and displaying timeseries data. All functionality pictured below is enabled by the REST api functionality explained in the next section.

Because all timeseries data is attached to nodes, the first step is to navigate to the Data Query portion and run a query which will return the node timeseries data is attached to.

![image](uploads/a4eb23dae56d98a6500f7bddf262393b/image.png)

Currently the timeseries information is only available when selecting a node through the graph view.

Select a node, on the right-hand side of the graph view you should see the following sections – with Timeseries being the last in the list.

![image](uploads/f5d62ca79057caab87bc19d144c32433/image.png)

Once you have selected a node, you can click on the Timeseries Data drop-down to find this menu.

![image](uploads/0c01c20c957ab2dd14aeaeacc2020110/image.png)

A node might have various kinds of timeseries data attached to it, each listed here. You will notice that the name reflects the same name you gave your transformation created in the previous step. This is important to note and will allow you to more easily manage the different timeseries data attached to a node.

Click the eye to bring up the search and visualization layer for timeseries data on that node.

![image](uploads/cdfa8480efe3b3d1f6de44694d6e3fae/image.png)

Currently only basic time search functionality on the primary timestamp is supported. You may select a date range and have your data returned from within that time range. More features are slated to be added, and more features exist on the REST endpoint than what are available on the Admin Web App.

Once you&#39;ve selected your time range, click &quot;Search&quot;. After you&#39;ve searched you can page through the data using the table controls, as well as order the data based on any of the columns available to you.

You will also see a new section appear called &quot;Visualization&quot;. This section contains some basic visualizations, currently limited to a line graph. Simply follow the on-screen prompts to create a basic graph.

### Via the REST API

**Note:** Like the Admin Web App prior to attempting to query timeseries data you must know what node your timeseries data is attached to, it is your basis for all timeseries queries and is encoded in the URL you must POST a GraphQL formatted query to.

**Dynamic GraphQL Schema**

In GraphQL, schema is generally defined prior to running the application. The schema determines what kinds of queries can be made, how they&#39;re structured, and what functions they access in the program to populate the users&#39; results. The first iteration of this functionality followed this pattern, but we found the system to be unwieldy and hard to understand. Instead, Deep Lynx dynamically generates a schema each time you interact with the GraphQL endpoint for a given container and node.

Currently, the generated schema&#39;s types of maps 1:1 to a to the timeseries data structure attached to a node. So, for example if node contains timeseries data in two different formats, one named HeaterTempt and the other HeaterPower, you will able to query those two different structures differently. More information on how to accomplish these queries can be found in the next major section.

**Introspection**

You can use introspection at any time to get a complete list of all potential types, and other information, at any time. This is useful as your schema might be different from another user&#39;s based on the container and node you are querying. This is also helpful because we must perform a slight conversion on your Transformation/Timeseries Table names to make them work with GraphQL – and introspection allows you to see exactly how we might have named your custom type.

Much like normal queries, you would POST your introspection GraphQL query to `{{yourURL}}/containers/{{containerID}}/graphs/nodes/{{nodesID}}/timeseries` - and much like normal queries, your POST body should be a JSON body with the following two fields - query and variables. query is an escaped string containing your GraphQL query. variables is a JSON object containing any variables which were included in your query.

More information on formatting a query can be found here - https://graphql.org/learn/serving-over-http/.

Here is an example introspective query - this one simply returns a list of all possible GraphQL types by name.

```

{ 
  __schema { 
    types { 
      name 
    } 
  } 
} 


```

Note: Not all types that are returned by this query are Timeseries/Transformation types. Some might be native GraphQL types.

**Writing Queries**

\*\*Please keep in mind that this is actively under construction, meaning things may change slightly and new features may be added. We will endeavor to keep this guide up to date, but if in doubt please contact the development team.\*\*

We will not spend a large amount of this guide on \*how\* to make a GraphQL request. We feel this topic is covered well in other guides, as well as the [official documentation]( https://graphql.org/learn/serving-over-http/) . We follow all standard practices in how a GraphQL query is structured as a JSON object for POSTing to an HTTP endpoint. This guide also assumes that while we display a GraphQL query in its object form, it must be encoded as a string and included in a JSON object as the `query` property.

The \*\*most important thing\*\* to remember is that the endpoint to which you send all GraphQL queries (via HTTP POST request) is the following:

`{{yourURL}}/containers/{{yourContainerID}}/graph/nodes/{{nodeID}}/timeseries`

**Querying Timeseries Data**

The objective of querying timeseries data is to allow the user to swiftly retrieve all timeseries data within a time range and which match a certain set of filters based on the user created timeseries database table&#39;s columns.

The following steps will demonstrate how a user will receive timeseries data for a given node which has a timeseries structure named `PrimaryHeatPipe`.

A user must know the name of the GraphQL type for &quot;PrimaryHeatPipe&quot;. This is done most easily by running the introspective query listed earlier in this page and searching for a type by, or close to, that name. In this case the name of the GraphQL type should be the exact same – &quot;PrimaryHeatPipe&quot;. Note: table names that consist of more than one word will have their spaces replaced by the \_ character. So &quot;Maintenance Entry&quot; would become &quot;Maintenance\_Entry&quot; in the GraphQL schema. A transformation table whose name starts with a number will have \_ prepended to its name. So &quot;1 Maintenance&quot; would become &quot;\_1\_Maintenance&quot;.

Optional - Just like on the main GraphQL schema, you can run an introspective query on the &quot;Requirement&quot; type to see what fields may exist for you to request and query against. The following query illustrates how to accomplish this. The fields returned from this query represent all valid fields upon which you can filter or request, as well as their datatypes.

```
{
    PrimaryHeatPipe
        heaterTemp
        dateTime
        …… // the above fields and any additional fields map directly to the column names of the table the user designed
        _record {
            count // total count of all records returned as part of query, regardless of limit and page	
            metadata // json response containing metadata for entry, such as failed conversions
            nodes // an array of all node ids this timeseries entry is attached to
        }
    }
}

```

You might see the following response

```
{
    "data": {
        "PrimaryHeatPipe": [
            {
                "heaterTemp": 139.8,
                "dateTime": "1648651239000",
                "_record": {
                    "count": 60
                }
            }, ….
```


Field names will map directly to your column names on the table you created via the transformation.

**Filtering Results**

There are many cases that instead of simply listing results users might need to filter our results based on column information or constraints. Each column in your created table will be available to be filtered upon as well as a \_record object which will allow you to sort by values and limit/page results. Here is a brief demonstration of a query on `PrimaryHeatPipe` that fetches results who&#39;s values lie between a certain date range and who&#39;s heater temperature is above a certain threshold.

```
{
    PrimaryHeatPipe (_record: {sortBy: "dateTime",sortDesc: true} dateTime: {
        operator: "between", value: ["2022-03-20", "2022-03-31"]
        } heaterTemp: {operator: ">" ,value: 150}){
        heaterTemp
        dateTime
        _record {
            count
        }
    }
}
```


Please note that for each potential column you must pass an object with the following properties: operator and value. Value may also be an array of values – and the type of this field must match the type of column of your created table. More information can be found when doing an introspective query for your type.

The operator field may contain any of the following values.
| Operator | Description | Returns | Example |
|----------|-------------|---------|---------|
| `eq` | Equals or equal to. This is the implicit behavior. | All timeseries with specified fields matching the expression | (name: {operator: “eq”, value: “test”}) |
| `neq` | Non-equal or not equal to. | All entries except those with specified fields matching the expression | (name: {operator: “neq”, value: “test”}) |
| `like` | Matches results against a passed-in pattern. Uses wildcard `%` for any number of characters and `_` to match 1 character. Wildcard behavior mimics that of [Postgres](https://www.postgresql.org/docs/9.3/functions-matching.html). | All nodes whose specified fields match the given pattern | (name: {operator: “like”, value: “%M21%”}) searches for "M21" anywhere in the name |
| `in` | Matches one result from an array of options. | All entries whose specified fields match one option in the array | (name: {operator: “in”, value: \[“test”, “test2”\]}) |
| `between` | Matches results who’s specified value falls between a user defined range. | All entries who’s value fall between a range , used extensively when querying against the primary timestamp | (dateTime:{operator: "between", value: \["2022-03-20", "2022-03-31"\]}) |
| `>`, `<` , `<=` , `>=` | Check if a numerical field is less than or greater than a certain value. | All nodes whose specified fields are greater than or less than the given value) | (heaterTemp: {operator: “>”, value: 150}) |

