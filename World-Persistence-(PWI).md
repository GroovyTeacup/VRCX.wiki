# PWI: VRCX Persistent World Interface

This feature aims to give content creators the ability to store user-machine-specific string data in a local database, thereby facilitating a level of data persistence within VRChat worlds not easily possible otherwise.

## Overview

Without an easy, reliable way for VRChat worlds to maintain persistent data or save states, it is yet another way creators are limited when it comes to creating content in VRC. PWI tries to bridge this gap by providing a system to store arbitrary string data on a local database for each user.

## Limitations

- Users must have VRCX installed with Logging enabled for the API to function.
- Users must enable "Allow Untrusted URLs" to facilitate world-VRCX communication, as loopback URLs like 127.0.0.1 aren't whitelisted.
- Due to reliance on log files for data retrieval from worlds, this system isn't available to quest users.

## Operation

VRCX operates a local webserver listening on port 22500 on 127.0.0.1. This server is your interface for retrieving data from the local database using VRChat's String Loading. However, due to limitations like the 5 second-per-request limit on string loading and static URL requirements in Udon/UdonSharp, other functions aren't feasible.

The data is stored as key-value pairs in the database with each world having a unique 'pool' of these pairs accessible only to that world.

## Usage: Overview

1. Initialize a valid connection to VRCX using the `/vrcx/data/init` endpoint. This will provide a connection key in the response, necessary for storing new data. You can make this and the following requests with [Udon String Loading](https://docs.vrchat.com/docs/string-loading)

2. Retrieve data using the `/vrcx/data/get` or `/vrcx/data/getbulk` endpoints to request data from the database using specific keys. You can define the URLs needed for the keys you want to retrieve at compile time and request them afterwards. You don't need a connection key for this.

**Example request**: `http://127.0.0.1:22500/vrcx/data/get?key=test`

3. Store data in the local database by logging data to VRChat's log file, adhering to following format. Not following this format or not providing a valid connection key will result in the data not being stored. Test your requests! Use [VRCJson](https://docs.vrchat.com/docs/vrcjson) for parsing and serializing json

**Example request**: `[VRCX-World] {"requestType": "store", "connectionKey": "test-connection-key", "key": "test", "value": "testvalue"}`

[**Example UdonSharpBehaviour**](https://gist.github.com/GroovyTeacup/73e71979043b5a57eb146d0a02e90ed0)

**Each individual world has a total data cap of 10MB shared across all their data entries. If the world hits this cap, all subsequent storage requests will fail.**

# Endpoints

## /vrcx/status

**Description:** This endpoint just returns a blank '200 OK' response when called. You can use it to check if VRCX is running and initialized on the user's machine.

**Usage:** `http://127.0.0.1:22500/vrcx/status`

## /vrcx/data/init

**Description:** Initializes a connection to PWI. This must be called before any other endpoints or logging can be used.

**URL:** `/vrcx/data/init`

**Parameters:**

- `debug`: (boolean) If true, the current world ID will be set to `wrld_12345` and the connection key will be set and returned as `12345`. This is useful for testing your implementation without having to be in a world.

**Response:** JSON object with the following properties:

- `ok`: (boolean) Indicates whether the request was successful.
- `data`: (string) The connection key for the current world. Null if request failed or data is not present.
- `error`: (string) Contains an error message if the request was not successful. Null otherwise.

**Status Codes:**

- `200 OK`: The request was successful.
- `500 Internal Server Error`: VRCX failed to get the current world id for some reason.
- `503 Service Unavailable`: The VRCX world data service is not yet initialized or is currently loading.

## /vrcx/data/get

**Description:** Retrieves a single value from the local database.

**URL:** `/vrcx/data/get`

**Example Request:** `http://127.0.0.1:22500/vrcx/data/get?key=test`

**Parameters:**

- `key`: (string) The key to retrieve the value of.
- `world`: (string) (Optional) A world ID to retrieve the given key from. The world in question must allow external reads otherwise the request will fail. If the world specified isn't in the DB or doesn't allow external reads, `ok` will be false, `error` will have a message with details, and `data` will be null with code `200`.

**Response:** JSON object with the following properties:

- `ok`: (boolean) Indicates whether the request was successful.
- `data`: (string) The value of the key in the local database. Null if request failed.
- `error`: (string) Contains an error message if the request was not successful. Null otherwise.

**Status Codes:**

- `200 OK`: The request was successful.
- `400 Bad Request`: The request was missing the `key` parameter.
- `404 Not Found`: The key was not found in the local database.
- `503 Service Unavailable`: The VRCX world data service is not yet initialized or is currently loading.

## /vrcx/data/getbulk

**Description:** Retrieves multiple values from the local database.

**URL:** `/vrcx/data/getbulk`

**Example Request:** `http://127.0.0.1:22500/vrcx/data/getbulk?keys=test,test2`

**Parameters:**

- `keys`: (string) A comma-separated list of keys to retrieve the values of.

**Response:** JSON object with the following properties:

- `ok`: (boolean) Indicates whether the request was successful.
- `data`: (object) An object containing the values of the keys in the local database in a key:value format. Null if request failed.
- `error`: (string) Contains an error message if the request was not successful. Null otherwise.