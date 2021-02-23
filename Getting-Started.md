In order to get Deep Lynx set up in a local environment for development and testing purposes, please follow these steps and requirements:

**Requirements**

- node.js 12.x 
- Typescript ^3.5.x
- npm ^6.x
- Docker ^18.x - *optional* - for ease of use in development
- Docker Compose ^1.x.x - *optional* - for ease of use in development
- Private RSA key. This is used for encryption of sensitive data. If you need help on generating a private key, we recommend using `openssl` to do so. Here is a [tutorial](https://www.scottbrady91.com/OpenSSL/Creating-RSA-Keys-using-OpenSSL)

***Data Source Requirements***

- **Required** - PostgreSQL ^11.x 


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
 
### Create Your Ontology
Now that Deep Lynx is up and running, you must first create an ontology before you can begin storing data. Simply put, ontologies are a formal way to describe taxonomies and classification networks. In Deep Lynx [creating an ontology is easy](https://github.com/idaholab/Deep-Lynx/wiki/Creating-an-Ontology).

A container may be created from an existing ontology (.owl) file. This functionality is provided through an API endpoint `/containers/import`. Either a local file or URL pointing to a .owl file may be provided. Please note that if the URL is pointing to a file in GitHub, you must provide the link to the raw version of the file.

The URL should be provided through a `path` parameter. Additionally, the `name` of the container to be created must be provided and a `description` may be provided as well. The description can be either a string of text or the XML element that should be interpreted as containing the description, such as `obo:IAO_0000115`.

The ontology must be in a certain format to be properly parsed and stored in Deep Lynx. Please adhere to the following guides:  
* Each class, relationship, and data property should have at most one definition annotation. It is expected that the `obo:IAO_0000115` annotation is used for class definitions. Please open a GitHub issue if this will not work for your needs.
* Certain characters cannot be parsed correctly. A container import attempts to remove such characters, but please open a GitHub issue if you are unable to import the ontology file due to this sort of issue.  
 
### *Optional* - Populating Deep Lynx with the DIAMOND Ontology
There is an active ontology used for nuclear applications that can serve as a functional example. This below example points to the raw version of the DIAMOND ontology: https://raw.githubusercontent.com/idaholab/DIAMOND/master/diamond.owl

In your .env you should be able to determine your end point. Following our configuration included in the repo it would be: localhost:8090/containers/import

A tool that would allow you to test your locally hosted install would be Postman located at: https://www.postman.com/downloads/

In api_documentation there is an up-to-date postman .json file you can use to import the collection to your local Postman


