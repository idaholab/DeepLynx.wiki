Creating an ontology in Deep Lynx requires knowing both how an ontology is described in Deep Lynx terms and the individual API calls needed to transform that description into a stored ontology. These steps will familiarize you with the steps and terms necessary to create an ontology ready to accept data.


### 1. Create a Container
A Container is like a bucket - in Deep Lynx it contains your ontology definitions as well as the data that you've ingested under that ontology. Containers have information about data sources, class mapping, user permissions, and more. A valid, active Container is required before a user can create an ontology, manage data sources, or ingest data. 

Creating a container is easy, simply POST this required information to `{baseURL}/containers`
```
{
    name: "Test Container",
    description: "Test Container Description"
}
```