**Installation Gotchas**

* When running `npm run migrate` you should see some kind of output regardless of success or failure. If you see no output, but the program exits without errors do not assume the migrate ran correctly. Check your node version as silent errors of this type are generally present when running an unsupported node version.

* If you have installed a version of PostgreSQL and are attempting to use the Docker version of PostgreSQL included in this repository, you will need to insure that your local copy of Postgres is not currently running. It will prioritize itself over the Docker PostgreSQL.

* If you're planning on uploading actual files you **must** have the `FILE_STORAGE_METHOD` set. If you're using the `filesystem` storage method, insure that you have also set `FILESYSTEM_STORAGE_DIRECTORY` and that it points to a directory that the DL instance has read/write permissions to.
* You must provide a valid RSA private key to DeepLynx so that it can store encrypted information. DeepLynx will only error on those operations if you're missing the key, so you might not catch that until later.

* If you are having difficulties authenticating in the Admin Web GUI (when using it in a non-bundled moded) - insure that you've setup the OAuth Application correctly and that the Admin Web GUI is configured correctly. Find more information [here](https://gitlab.software.inl.gov/b650/Deep-Lynx/-/wikis/Admin-UI).

* When attempting to access the bundled admin web GUI at `{{your base URL}}` fails, insure that you have either run `npm run build:dev` prior to running `npm run start`, or simply use `npm run start-with-web` to combine theses steps.

* When using the Dockerfile you must insure you update the environment variables inside the Dockerfile itself with the proper values.

* When developing the AdminWebApp, be sure to open the AdminWebApp folder in vscode as an individual project (instead of opening the DeepLynx folder) so that you can take advantage of intellisense. This also gets rid of many "errors" that the IDE detects. 