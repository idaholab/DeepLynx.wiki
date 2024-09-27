To set up a dockerized DeepLynx instance:

1. Install the latest version of Docker
2. Clone the DeepLynx [repository](https://github.com/idaholab/Deep-Lynx/tree/development)
3. Navigate to the DeepLynx repository in your terminal/command line/Powershell
4. Type `docker compose pull` and wait for the process to finish
5. Type `docker compose up --attach deep-lynx` and hit enter
6. To terminate hit Cntrl-C or Cntrl-D

To import the Athena DeepLynx container:

1. Download the files found [here](https://github.com/user-attachments/files/17168824/Athena.Demo.Files.zip)
2. Create a new DL container with the AthenaDT.owl ontology
3. Under "Container Administration"/"Import Container", check the "Data Sources" and "Type Mapping and Transformations" box and import the Athena DT_Container_Export.json file
4. Enable the Data Source ("Data Management"/"Data Sources") and all the mapping checkboxes ("Data Management"/"Type Mappings")
5. Under the "Data Management"/"Import Data" page, upload bt_equipment 1.csv
6. Navigate to "Data"/"Data Viewer". You should see a graph like this:
<img width="1380" alt="image" src="https://github.com/user-attachments/assets/d04cc06d-c3be-439e-a8f1-da0f315e64a2">
