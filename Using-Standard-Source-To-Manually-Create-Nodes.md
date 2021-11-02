A Standard data Source, you must use the appropriate endpoint to upload your data into DeepLynx. Please note that this is one of two methods for ingesting data into DeepLynx, and that this method is generally avoided. Instead use the automated system of ingestion and Type Mapping described later in this wiki.

![image](uploads/9fea6f14f4ecde606b5cc44e68a9c5d9/image.png)

To insert data there is a need to fill out a body like below which creates a node with the type of "Sensor" and an original data id of "fk_01".

```
{
    "container_id": "previous created container's id",
    "original_data_id": "fk_01",
    "data_source_id": "previously created Data Source ID",
    "metatype_id": "Sensor Metatype ID",
    "properties": {}
}
```

In order to do so there are a few steps:

1. The container ID can be gathered by looking at the URL in the Admin GUI.

![image](uploads/2af47fe303f105dbd19a6b104b64031f/image.png)

2. The original data ID is simply whatever the key in your original system would be for the record. In this test case there is no originator system.

3. Data Source ID is the id of the data source in this case it is our Standard data source.

![image](uploads/76a6af19dbd1c8c2c1bba2629a24e714/image.png)


4. Metatype ID is how it will be mapped into the ontology. In this case I want a ElectricMeter item. You can find the Metatype ID by navigating to Ontology -> Metatypes and searching for your desired Metatype. You can then copy the ID from the table for said Metatype.


![image](uploads/359e3613205f60a880a0395d9a4dcf05/image.png)


![image](uploads/e7cb4ba67c1506525b595d76ce7c48d4/image.png)
 

5. Next it is time to actually create a node.  


![image](uploads/30db75b51ff6fe12363e59f6edc74ba0/image.png)


6. Lets confirm that a node now exists

If using DeepLynx


![image](uploads/144cd44480ddf1894fc03aee52ad180c/image.png)


If using Postman


![image](uploads/c20c4fb602ede15f6ff741deeaae2aba/image.png)
