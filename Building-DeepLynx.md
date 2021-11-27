**Steps**  
1. NodeJS must be installed. You can find the download for your platform here: https://nodejs.org/en/download/ **note** - Newer versions of Node may be incompatible with some of the following commands. The most recent version tested that works fully is 16.13.0 - the latest LTS version.  

2. Clone the DeepLynx [repository](https://gitlab.software.inl.gov/b650/Deep-Lynx/-/tree/master).

3. Run `npm upgrade && npm install` in your local DeepLynx directory.

![image](uploads/65508cb1b9f6ef6f8ad7c29ca7ae502c/image.png)
![image](uploads/1036fcc0f2a8a7691e93e521c6d38e6c/image.png)

4. Copy and rename `.env-sample` to `.env`.

5. Update `.env` file. See the `readme` or comments in the file itself for details. Ensure that you update the ENCRYPTION_KEY_PATH environment variable in `.env` to reflect the absolute path of a RSA private key.
 
6. **optional** - If you would like to use Docker rather than a dedicated PostgreSQL database, please follow these steps:  
     - Ensure Docker is installed. You can find the download here: https://www.docker.com/products/docker-desktop.  
     - Run `npm run docker:postgres:build` to create a docker image containing a Postgres data source.  
     - Mac users may need to create the directory to mount to the docker container at `/private/var/lib/docker/basedata`. If this directory does not exist, please create it (you may need to use `sudo` as in `sudo mkdir /private/var/lib/docker/basedata`).  
     - Verify that image is properly created. See below.
![image](uploads/e1d906d0399b1e4f890bf61035e5b64c/image.png)
     - Run `npm run docker:postgres:run` to run the created docker image (For Mac users, there is an alternative command `npm run mac:docker:postgres:run`).  

7. Run `npm run migrate` to create the database and schema within a PostgreSQL database configured in the `.env` file.  

8. Run `npm run build:dev` to build the internal modules and bundled administration GUI.
![image](uploads/72791227158a46ba389346566f745ccb/image.png)

![image](uploads/0689b5b57871b80c9480ad6f4177c34a/image.png)


9. A private key file is required to start Deep Lynx. This file is used for various processes related to user management, data export, etc. A key file can be created by simply using the [OpenSSL](https://www.openssl.org/) library. A command such as `openssl genrsa -out private-key.key 2048` will create a private key that will be safely ignored by the `.gitignore`. After the private key file is created, please provide the path to it with the `ENCRYPTION_KEY_PATH` environment variable.  


10. Run `npm run watch` or `npm run start` to start the application. See the `readme` for additional details and available commands. **This command starts a process that only ends when a user terminates with Cntrl+C or Cntrl+D - you will see a constant feed of logs from this terminal once you have started Deep Lynx. This is normal.**
![image](uploads/c04ddc5cfea2b77ffe47287d8c213700/image.png)

**Note:** DeepLynx ships with a Vue single page application which serves as the primary UI for the DeepLynx system. While you can run this [separately](https://gitlab.software.inl.gov/b650/Deep-Lynx/-/wikis/Administration-Web-App-Installation) (and it's recommended to do so if you're developing it) we suggest you use the `npm run start-with-web` command or `npm run build:dev` and `npm run start` to build and deploy the included Vue app alongside DeepLynx. This process may take a few minutes each time.

**The bundled admin web GUI can be accessed at `{{your base URL}}` - default is `localhost:8090`**
