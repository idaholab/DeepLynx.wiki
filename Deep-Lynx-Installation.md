
**Steps**  
1. NodeJS must be installed. You can find the download for your platform here: https://nodejs.org/en/download/ **note** - Newer versions of Node may be incompatible with some of the following commands. The most recent version tested that works fully is 13.10.1.  
2. Clone the Deep Lynx [repository](https://github.com/idaholab/Deep-Lynx)
3. Run `npm upgrade && npm install` in your local Deep Lynx directory
4. Copy and rename `.env-sample` to `.env` 
5. Update `.env` file. See the `readme` or comments in the file itself for details.If you are not using Docker, ensure that you update the ENCRYPTION_KEY_PATH environment variable in `.env` to reflect the absolute path of a RSA private key.
6. Run `npm run build:dev` to build the internal modules.  
7. **optional** - If you would like to use Docker rather than a dedicated PostgreSQL database, please follow these steps:  
     - Ensure Docker is installed. You can find the download here: https://www.docker.com/products/docker-desktop  
     - Run `npm run docker:postgres:build` to create a docker image containing a Postgres data source  
     - Mac users may need to create the directory to mount to the docker container at `/private/var/lib/docker/basedata`. If this directory does not exist, please create it (you may need to use `sudo` as in `sudo mkdir /private/var/lib/docker/basedata`)  
     - Run `npm run docker:postgres:run` to run the created docker image (For Mac users, there is an alternative command `npm run mac:docker:postgres:run`)  
8. Run `npm run migrate` to create the database and schema within a PostgreSQL database configured in the `.env` file.  
9. Run `npm run watch` or `npm run start` to start the application. See the `readme` for additional details and available commands.  
10. **optional** - Deep Lynx ships with an experimental Admin Web GUI. Find information on how to install and configure that [here](https://github.com/idaholab/Deep-Lynx/wiki/Admin-UI).

**Installation Gotchas**

* When running `npm run migrate` you should see some kind of output regardless of success or failure. If you see no output, but the program exits without errors do not assume the migrate ran correctly. Check your node version as silent errors of this type are generally present when running an unsupported node version.
* If you're planning on uploading actual files you **must** have the `FILE_STORAGE_METHOD` set. If you're using the `filesystem` storage method, insure that you have also set `FILESYSTEM_STORAGE_DIRECTORY` and that it points to a directory that the DL instance has read/write permissions to.
* You must provide a valid RSA private key to Deep Lynx so that it can store encrypted information. Deep Lynx will only error on those operations if you're missing the key, so you might not catch that until later.
* If you are having difficulties authenticating in the Admin Web GUI - insure that you've setup the OAuth Application correctly and that the Admin Web GUI is configured correctly. Find more information [here](https://github.com/idaholab/Deep-Lynx/wiki/Admin-UI)

### Verifying Deep Lynx is working correctly
Here are a few simple ways you can verify that your installation of Deep Lynx is working correctly. 


* Send a simple GET request to your Deep Lynx instance's health check endpoint. This is located at `{host}/health` and should return a 200 OK HTTP status response if Deep Lynx is up and running correctly. (You can find where Deep Lynx is exposing it's HTTP server by checking the `ROOT_ADDRESS` and `SERVER_PORT` environment variables - by default it should be `localhost:8090`)
* Verify that the database specified with the `CORE_DB_CONNECTION_STRING` and `DB_NAME` exists and that it has been populated with multiple different schemas.
* Navigate to your Deep Lynx's login page (default is http://localhost:8090/). If you had your environment variables instruct Deep Lynx to create a default User, attempt to login with said User.