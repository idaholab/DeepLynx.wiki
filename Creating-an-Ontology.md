Creating an ontology in Deep Lynx requires knowing both how an ontology is described in Deep Lynx terms and the individual API calls needed to transform that description into a stored ontology. These steps will familiarize you with the steps and terms necessary to create an ontology ready to accept data. See the API documentation that's part of this repository for more information on the individual API calls, their required properties, and response bodies.


### 1. Create a Container
A Container is like a bucket - in Deep Lynx it contains your ontology definitions as well as the data that you've ingested under that ontology. Containers have information about data sources, class mapping, user permissions, and more. A valid, active Container is required before a user can create an ontology, manage data sources, or ingest data. 

Creating a container is easy, simply POST this required information to `{baseURL}/containers`
```
{
    name: "Test Container",
    description: "Test Container Description"
}
```

### 2. Create Types/Classes (Metatypes)
The next step in creating your ontology is uploading your classes or types. In Deep Lynx we refer to classes/types as **Metatypes** and their properties as **Metatype Keys**.

Creating a Metatype is easy, simply POST this required information to `{baseURL}/containers/{container-id}/metatypes`. (keep in mind that you cannot create two Metatypes with the same name.)
```
{
    name: "Test Class",
    description: "Test Class Description"
}
```

Once you've successfully created a Metatype, you can add its properties by adding Metatype Keys to it by POSTing a similar request body below to `{baseURL}/containers/{container-id}/metatypes/{metatype-id}/keys`. Please see the API Documentation for more information on the request body and the optional parameters not shown here.
```
{
	"name": "Quantity",
	"required": true,
	"property_name": "quantity", // property_name maps to the json property name of an incoming data object
	"description":"Name of ",
	"data_type": "number",
	"defaultValue": 0
}
```

### 3. Create Relationship Types (Metatype Relationships)
The next step in creating your ontology is uploading your relationship types, or Metatype Relationships. 

Creating a Metatype Relationship is easy, simply POST this required information to `{baseURL}/containers/{container-id}/metatype_relationships`. (keep in mind that you cannot create two Metatype Relationships with the same name.)
```
{
    name: "Test Relationship",
    description: "Test Relationship Description"
}
```

Once you've successfully created a Metatype relationship, you can add its properties by adding Metatype Relationship Keys to it by POSTing a similar request body below to `{baseURL}/containers/{container-id}/metatype_relationships/{metatype-relationship-id}/keys`. Please see the API Documentation for more information on the request body and the optional parameters not shown here.
```
{
	"name": "Quantity",
	"required": true,
	"property_name": "quantity", // property_name maps to the json property name of an incoming data object
	"description":"Name of ",
	"data_type": "number",
	"defaultValue": 0
}
```

### 4. Associate Metatypes - Metatype Relationship Pairs
Now that you've created Metatypes and Metatype Relationships, along with their keys, you can start creating relationships between types. In order to do this you must have the three things - the parent Metatype ID, the child Metatype ID, and a Metatype Relationship ID of the type you wish this relationship to be. With this information you can now create a Metatype Relationship Pair

Once you have that relationship information POST it to `{baseURL}/containers/{container-id}/metatype_relationship_pairs`
```
{
	"name": "Relationship Pair Test",
	"description": "Relationship Pair Test Description",
	"origin_metatype_id": "",
	"destination_metatype_id": "",
	"metatype_relationship_id": "",
	"relationship_type": "many:many" // valid values are many:many, one:one, one:many, many:one
}
```
