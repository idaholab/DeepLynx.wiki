DeepLynx now supports the ability to connect directly to a datasource via the web socket protocol. This article walks you through how to make a web socket connection to both standard and timeseries datasources. The screenshots included in this article are from a websocket connection in [Postman](https://www.postman.com/). If you are following along in Postman, this article assumes that you have created a workspace, which may require you to create a an account.

![#1](Workspaces)

### Creating an empty Websocket request in Postman

To create a websocket request, click the "New" button at the top of the left-hand panel in Postman.

![#2](New-button)

You will see a menu similar to the following. Click "WebSocket Request".

![#3](Websocket-button)

You should be greeted with the following screen.

![#4](Blank-request)

### Websocket URL and headers

In order to create a websocket connection with your DeepLynx instance, there are two main elements needed: The URL and the headers. For the server URL, enter the following:

`{{baseURL}}/containers/{{containerID}}/import/datasources/{{dataSourceID}}`

Where the variables in the URL match the following:

| variable | description | example |
| -------- | ----------- | ------- |
| `baseURL` | The address of your DeepLynx instance. Be sure that the address is prefixed with `ws://` and not `http://` or `https://`. | `ws://localhost:8080` |
| `containerID` | The ID of the container with which you are connecting. | `12` |
| `dataSourceID` | The ID of the data source with which you are connecting. Note that there is no way to distinguish between standard vs timeseries data sources, so be sure that you know which category your data source belongs to. | `15` |

In addition to the URL, you will need to authenticate your request using an API key and secret. **This differs from regular HTTP requests, as those require a token whereas sockets require key-secret pairs.** For more information on generating key-secret pairs (in case you forgot yours or don't have one), check out [this article](Generating-and-Using-API-Keys-Token).

Once you have your key and secret, select the "Headers" tab and enter them into fields entitled `x-api-key` and `x-api-secret` as follows:

![#5](key-secret)

### Checking your connection

In order to establish a connection with your websocket, you can either click the "Connect" button to the right of your server address, or you can simply attempt to send a request.

![#6](connect)

After your first successful connection to the web socket, you should see a response message similar to this:

![#7](status-ready)

In order to further test connection, you can send a `ping` message to the server by typing `ping` in the "Compose" text field and sending your message. If everything is working as planned, you should recieve a `pong` message in return.

![#8](ping)

Connection errors could be due to multiple causes. Check out the [Error Handling section](Web-sockets#error-handling) for more information.

### Standard Data Ingestion

test test 123

### Timeseries Data Ingestion

test test 123

### Error Handling

There are two expected error codes generated from a DeepLynx web socket connection: `401` and `404`. `401` indicates an authorization error and could mean that your key and secret are misconfigured. If you are working locally, this error could also occur as the result of a missing library. Be sure that you are on a branch of DeepLynx which supports websockets and that you have run `npm upgrade` and `npm install` recently to update any new node packages that may be needed.

![#9](401)

`404` could indicate that your server address points to an invalid endpoint, or that there is an error in your request message. Ususally in the latter case, you will receive an error message telling you what is wrong with your payload.

![#10](404)