A Standard data Source, you must use the appropriate endpoint to upload your data into DeepLynx.

![image](uploads/9fea6f14f4ecde606b5cc44e68a9c5d9/image.png)

To insert data there is a need to fill out a body like below which creates a Sensor with a foreign key of fk_01, a primary key of sensor_01

{
    "container_id": "5a84e497-92f8-49c7-87be-2bdbd20e6ac3",
    "original_data_id": "fk_01",
    "data_source_id": "sensor_01",
    "metatype_id": "Sensor",
    "modified_at": "optional - set to update node along with the original data id to update if it exists",
    "properties": {}
}

In order to do so there are a few steps:

1. The container ID can be gathered by looking at the URL in the Admin GUI.

![image](uploads/2af47fe303f105dbd19a6b104b64031f/image.png)

2. The original data ID is simply whatever the key in your original system would be for the record. In this test case there is no originator system.

3. Data Source ID is the uuid of the data source in this case it is our Standard data source.

![image](uploads/76a6af19dbd1c8c2c1bba2629a24e714/image.png)


4. Metatype ID is how it will be mapped into the ontology. In this case I want a ElectricMeter item. There currently exists no way to get metatype ID out of the Admin GUI


![image](uploads/359e3613205f60a880a0395d9a4dcf05/image.png)


![image](uploads/e7cb4ba67c1506525b595d76ce7c48d4/image.png)
 

5. Next it is time to actually create a node.  


![image](uploads/30db75b51ff6fe12363e59f6edc74ba0/image.png)


6. Lets confirm that a node now exists

If using DeepLynx


![image](uploads/144cd44480ddf1894fc03aee52ad180c/image.png)


If using Postman


![image](uploads/c20c4fb602ede15f6ff741deeaae2aba/image.png)


7. Finally, once data has been uploaded it is stored as an Import in the “imports” table. 

Each Import contains the data, status, and data source that data belongs to. Data is stored in a column prefixed by the data type – e.g. json_data or csv_data. 

Once an Import has been created and the data stored, automated processes will parse the original data payload into individual data chunks. Each chunk is stored in the “data_staging” table as a JSON object. In order to process non-JSON data, a processor should be created that is called when an Import is converted from single record to data chunks and inserted into “data_staging”. 

Currently, only the JSON processor is active. It will automatically, using database triggers and cron jobs, take and chunk the data from an Import into data_staging.