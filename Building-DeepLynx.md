If each of the following numbered steps are completed, then DeepLynx will be installed correctly. Common installation gotchas are discussed [here](Gotchas.md). Installation can be verified [here](Verifying-Installation.md).

### **Steps**  
1. NodeJS must be installed. You can find the download for your platform here: https://nodejs.org/en/download/ **note** - Newer versions of Node may be incompatible with some of the following commands. The most recent version tested that works fully is 16.13.0 - the latest LTS version.  

2. Clone the DeepLynx [repository](https://gitlab.software.inl.gov/b650/Deep-Lynx/-/tree/master).

3. Run `npm upgrade && npm install` in your local DeepLynx directory.

![image](uploads/65508cb1b9f6ef6f8ad7c29ca7ae502c/image.png)
![image](uploads/1036fcc0f2a8a7691e93e521c6d38e6c/image.png)

4. Copy and rename `.env-sample` to `.env`.

5. Update `.env` file. See the `readme` or comments in the file itself for details. Ensure that you update the ENCRYPTION_KEY_PATH environment variable in `.env` to reflect the absolute path of a RSA private key.
 
6. To build the database using docker, follow step **a**. To use a dedicated PostgreSQL database, follow step **b**. Then continue to step 7.   

- 6a) Building the database using Docker:  
     - Ensure Docker is installed. You can find the download here: https://www.docker.com/products/docker-desktop.  
     - Run `npm run docker:postgres:build` to create a docker image containing a Postgres data source.  
     - Mac users may need to create the directory to mount to the docker container at `/private/var/lib/docker/basedata`. If this directory does not exist, please create it (you may need to use `sudo` as in `sudo mkdir /private/var/lib/docker/basedata`).  
     - Verify that image is properly created. See below.
![image](uploads/e1d906d0399b1e4f890bf61035e5b64c/image.png)
     - Run `npm run docker:postgres:run` to run the created docker image (For Mac users, there is an alternative command `npm run mac:docker:postgres:run`).  
     - **Alternatively** you may use `npm run docker:timescale:run` to run a Postgres Docker image with the TimescaleDB extension already installed - to use TimescaleDB change the environment variable `TIMESCALEDB_ENABLED` to be `true`

- 6b) Building the database using a dedicated PostgreSQL database:  
     - Ensure PostgreSQL is installed. You can find the download here: https://www.postgresql.org/download/. Please see [this page](https://gitlab.software.inl.gov/b650/Deep-Lynx/-/wikis/DeepLynx-Requirements) for the latest requirements on PostgreSQL version.  
     - Run pgAdmin and create a new database. The database name should match whatever value is provided in the `CORE_DB_CONNECTION_STRING` of the `.env` file. The default value is `deep_lynx`.  
     - Ensure a user has been created that also matches the `CORE_DB_CONNECTION_STRING` and that the user's password has been set appropriately. The default username is `postgres` and the default password is `deeplynxcore`.  

7. Run `npm run migrate` to create the database and schema within a PostgreSQL database configured in the `.env` file.  

8. Run `npm run build:dev` to build the internal modules and bundled administration GUI.
![image](uploads/72791227158a46ba389346566f745ccb/image.png)

![image](uploads/0689b5b57871b80c9480ad6f4177c34a/image.png)


9. A private key file is required to start Deep Lynx. This file is used for various processes related to user management, data export, etc. A key file can be created by simply using the [OpenSSL](https://www.openssl.org/) library. A command such as `openssl genrsa -out private-key.key 2048` will create a private key that will be safely ignored by the `.gitignore`. After the private key file is created, please provide the path to it with the `ENCRYPTION_KEY_PATH` environment variable.  


10. Run `npm run watch` or `npm run start` to start the application. See the `readme` for additional details and available commands. **This command starts a process that only ends when a user terminates with Cntrl+C or Cntrl+D - you will see a constant feed of logs from this terminal once you have started Deep Lynx. This is normal.**
![image](uploads/c04ddc5cfea2b77ffe47287d8c213700/image.png)

**Note:** DeepLynx ships with a Vue single page application which serves as the primary UI for the DeepLynx system. While you can run this [separately](https://gitlab.software.inl.gov/b650/Deep-Lynx/-/wikis/Administration-Web-App-Installation) (and it's recommended to do so if you're developing it) we suggest you use the `npm run start-with-web` command or `npm run build:dev` and `npm run start` to build and deploy the included Vue app alongside DeepLynx. This process may take a few minutes each time.

**The bundled admin web GUI can be accessed at `{{your base URL}}` - default is `localhost:8090`**

### **Enabling TimescaleDB**

DeepLynx ships with the capability to utilize a Postgres plugin called TimescaleDB. We use this for the storage of time-series data as well as a potential target for raw data retention. This is a powerful tool and you must have it enabled in order to store time-series data on nodes.

1. Change the `TIMESCALEDB_ENABLED` environment variable to read `true`
2. Run `npm run migrate` - there are TimescaleDB specific migrations that must be ran in order for your installation to work correctly

**Note:** Once you enable TimescaleDB you **cannot** disable it. Please make sure you absolutely need this extension of DeepLynx before taking steps to enable.