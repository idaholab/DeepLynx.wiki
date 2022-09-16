## Importing an Ontology

Using an .owl file or URL, a container may be created from an existing ontology (.owl) file. If you previously completed installing the Admin GUI, you may use that to import an the owl file. This is the recommended method of importing an ontology. Please note that this is also available as an HTTP endpoint you can interact with directly. Please see the [API documentation](https://gitlab.software.inl.gov/b650/Deep-Lynx/-/blob/master/API%20Documentation/Core.swagger_collection.yaml) included in the DeepLynx codebase for more information.

![image](uploads/bcb97888cfd0aeee28175bddff3f9a20/image.png)

![image](uploads/2afb87944f47871dbc301e31a9caeebe/image.png)

![image](uploads/0e01c4baacce7570bf3f9cba21185ddb/image.png)

This functionality is also provided through an API endpoint `/containers/import`. Either a local file or URL pointing to a `.owl` file may be provided. Please note that if the URL is pointing to a file in GitHub, you must provide the link to the `raw` version of the file.

The URL should be provided through a path parameter. Additionally, the name of the container to be created must be provided and a description may be provided as well. The description can be either a string of text or the XML element that should be interpreted as containing the description, such as `obo:IAO_0000115`.

The ontology must be in a certain format to be properly parsed and stored in Deep Lynx. Please adhere to the following guides:

* An ontology (.owl) file can be saved in various formats. The currently supported format in Deep Lynx is `RDF/XML Syntax`. **Please ensure that you are attempting to upload an ontology in this format**. There are tools available like Protege that can be used for converting between different ontology file formats. 
* Each class, relationship, and data property should have at most one definition annotation. 
* It is expected that the `obo:IAO_0000115` annotation is used for class definitions. Please open a GitLab issue if this will not work for your needs.
* Classes, relationships (object properties), and data properties must have the `rdfs:label` annotation which provides the name of the item to be created.  
* Certain special characters cannot be parsed correctly. A container import attempts to remove such characters, but please open a GitLab issue if you are unable to import the ontology file due to this sort of issue. In general, please avoid the use of special characters outside the range of [a-zA-Z0-9_-] and space (in names and labels).

**Example - Populating Deep Lynx with the DIAMOND Ontology**
There is an active ontology used for nuclear applications that can serve as a functional example. This below example points to the raw version of the [DIAMOND ontology](https://raw.githubusercontent.com/idaholab/DIAMOND/master/diamond.owl).

In your `.env` file, you should be able to determine your endpoint. Following our configuration included in the repo it would be: `localhost:8090/containers/import`

A tool that would allow you to test your locally hosted install would be [Postman](https://www.postman.com/downloads/). You can import the [API documentation](https://gitlab.software.inl.gov/b650/Deep-Lynx/-/blob/master/API%20Documentation/Core.swagger_collection.yaml) into Postman in order to explore and test various imports.

## Manually Creating an Ontology
If there isn't an ontology for the data structure you need, you can create your own ontology. The tool used as a standard is [Protege](https://protege.stanford.edu/).

Creating an ontology in Deep Lynx requires knowing both how an ontology is described in Deep Lynx terms and the individual API calls needed to transform that description into a stored ontology. These steps will familiarize you with the steps and terms necessary to create an ontology ready to accept data. See the [API documentation](https://gitlab.software.inl.gov/b650/Deep-Lynx/-/blob/master/API%20Documentation/Core.swagger_collection.yaml) included in the DeepLynx codebase for more information on the individual API calls, their required properties, and response bodies.

### Manually Creating an Ontology through the API

1. Create a Container
A Container is like a bucket - in Deep Lynx it contains your ontology definitions as well as the data that you've ingested under that ontology. Containers have information about data sources, class mapping, user permissions, and more. A valid, active Container is required before a user can create an ontology, manage data sources, or ingest data.

Creating a container is easy, simply POST this required information to `{baseURL}/containers`.

```
{
    name: "Test Container",
    description: "Test Container Description"
}
```

2. Create Types/Classes (Metatypes)
The next step in creating your ontology is uploading your classes or types. In Deep Lynx we refer to classes/types as Metatypes and their properties as Metatype Keys.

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

3. Create Relationship Types (Metatype Relationships)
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

4. Associate Metatypes and Metatype Relationship Pairs
Now that you've created Metatypes and Metatype Relationships, along with their keys, you can start creating relationships between types. In order to do this you must have the three things - the parent Metatype ID, the child Metatype ID, and a Metatype Relationship ID of the type you wish this relationship to be. With this information you can now create a Metatype Relationship Pair

Once you have that relationship information POST it to `{baseURL}/containers/{container-id}/metatype_relationship_pairs`

```
{
	"name": "Relationship Pair Test",
	"description": "Relationship Pair Test Description",
	"origin_metatype_id": "",
	"destination_metatype_id": "",
	"relationship_id": "",
	"relationship_type": "many:many" // valid values are many:many, one:one, one:many, many:one
}
```

### Manually Creating an Ontology through the UI

Instead of creating the ontology through the API, you may also choose to create your ontology through the user interface through the following steps:

1. Create a container

In your browser, navigate to `{yourDeepLynxURL}`. This defaults to `localhost:8090`. Log in using your credentials and then you should see the following screen.

![image](uploads/6f52d2a0e1d94bcd6d694a9545bdce25/image.png)

Select "Create New Container" and only fill out the "name" and "description" fields. Click Save.

![image](uploads/cb87368d3b861c21aa525b991ecb9d73/image.png)

2. Create Types/Classes (Metatypes)

In the hamburger menu on the left-hand side of the dashboard, click "Metatypes" under "Ontology".

![image](uploads/6fa3542de8b883bc816d043236d8caab/image.png)

In the top-right corner of the screen, click "Create Metatype". You will see the following dialogue box. Create your metatype and then click "save". 

![image](uploads/58001b642e27f7a4926e34017d924895/image.png)

Once the metatype is saved, there should be a banner that pops up notifying you that your metatype has been created successfully. To add keys, you can either click the pencil icon under "Actions" in your metatype listing, or click "Edit Metatype" in the banner.

![image](uploads/ca3f61664a07ece49b677ff7efd0de06/image.png)

In the dialogue box that opens, click "new property" to create each metatype key. Note that the Property Name (the second field in the screenshot below) must not contain spaces, although it can contain underscores. Record the name and data type of the property, as well as a description and whether or not it is required. Scroll down and click "save "Create" when you're finished. Once you have added all the necessary properties, click save in the bottom right of the "Edit <metatype>" dialogue box.

![image](uploads/88638c4c1aacb3297b959f123fc4c7ac/image.png)

3. Create Relationship Types (Metatype Relationships)

In the hamburger menu on the left-hand side of the dashboard, click "Relationship Types" under "Ontology".

![image](uploads/5faa081376cd6e649b61eaddc4dc21e5/image.png)

In the top-right corner of the screen, click "Create Metatype Relationship". You will see the following dialogue box. Create your relationship and then click "save". 

![image](uploads/121a391aa031999ed18435e67a7d2f9f/image.png)

Once the relationship is saved, there should be a banner that pops up notifying you that your relationship has been created successfully. To add keys, you can either click the pencil icon under "Actions" in your relationship listing, or click "Edit Metatype Relationship" in the banner.

![image](uploads/0529d3812ab0596606cb28c6f42bc1a3/image.png)

In the dialogue box that opens, click "new property" to create each metatype key. Note that the Property Name (the second field in the screenshot below) must not contain spaces, although it can contain underscores. Record the name and data type of the property, as well as a description and whether or not it is required. Scroll down and click "save "Create" when you're finished. Once you have added all the necessary properties, click save in the bottom right of the "Edit <metatype>" dialogue box.

![image](uploads/1af9a65cd67703c1752e1e9425d84676/image.png)

4. Associate Metatypes and Metatype Relationship Pairs

In the hamburger menu on the left-hand side of the dashboard, click "Relationships" under "Ontology".

![image](uploads/8eee7f9943aed176ada560039024e04c/image.png)

In the top-right corner of the screen, click "Create Metatype Relationship Pair". You will see the following dialogue box. After adding a name and description, select the appropriate metatypes you want to link and the relationship which links them. Note that a metatype can relate to itself or other metatypes. Select the relationship type: `one:one`, `many:many`, `one:many` or `many:one`. Click "Save".

![image](uploads/1e400a9a2e41976dc74eb41236e39c2d/image.png)

Once you have imported or created your ontology, you can proceed with importing data, or creating test data of your own.