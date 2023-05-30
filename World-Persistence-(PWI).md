The VRCX Persistent World Interface (PWI) is a system intended to give content creators in VRChat the ability to safely and relatively easily store arbitrary string data on a local database for each user, effectively allowing worlds a limited form of data persistence for any users using VRCX.

### Why is this a thing?
Because, unfortunately, there is still no easy, reliable way for worlds to have any kind of persistent data/save state for users. This further limits the options and creativity of content creators, and since it's something 

### Limitations:
- A user must have VRCX installed and open and Logging enabled for the API to work.
- Since 127.0.0.1 and other loopbacks are not whitelisted URLs, a user must also have "Allow Untrusted URLs" enabled so that the world can communicate with VRCX.
- Since VRCX uses the log file to get data from worlds, this is not an option for quest users

### How it works:
VRCX hosts a local webserver on 127.0.0.1 listening on port 8081, of which the endpoints are documented below. This will be your interface for *getting* data from the local database, using VRChat's String Loading. Unfortunately, it's not feasible to use the webserver for much else, party because of the 5 second-per-request limitation on string loading, and because you can only request URLs in Udon/UdonSharp that have been defined at compile time.

Each entry in the database is stored as a key:value pair, and each world has its own 'pool' of these pairs that can only be accessed by that world.

#### How to use, rough overview

To start, a world must use the /vrcx/init endpoint to initialize a valid connection to VRCX. A connection key will be provided in the response, which will be required for storing new data.

To get data, a world just uses the /vrcx/get or /vrcx/getbulk endpoints to request data from the database under certain keys.
Your world can just define the URLs needed for the keys you want to retrieve at compile time, and they can be requested at any time afterwards.

An example request: `http://127.0.0.1:8081/vrcx/get?key=test`

To *store* data in the local database, instead worlds just... log their data to VRChat's log file, following a certain format.

An example request: `[VRCX-World] {"requestType": "store", "connectionKey": "test-connection-key", "key": "test", "value": "testvalue"}`


## /vrcx/init

### Description

Initializes the VRCX world data service.

### URL

`/vrcx/init`

### Method

`GET`

### Parameters

None

### Response

Returns a JSON object with the following properties:

- `OK` (boolean): Indicates whether the request was successful.
- `Data` (string): The connection key for the current world.
- `Error` (string): If the request was not successful, this property will contain an error message.

### Status Codes

- `200 OK`: The request was successful.
- `400 Bad Request`: The request was missing required parameters or was otherwise invalid.
- `500 Internal Server Error`: An error occurred while processing the request.
- `503 Service Unavailable`: The VRCX world data service is not yet initialized or is currently loading.