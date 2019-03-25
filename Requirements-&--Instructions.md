## Required software:

* NodeJS 10.x
* npm
* MongoDB

## Instructions

To run, download the repository, then in the same directory as package.json, run the following:

```java
npm install
```

modify the configuration file named under "/cfg/configure.js" with the desired values

```java
/* Network */
PORT_NUM - Port # to bind the API to
BIND_IP - IP to bind the API to           

/* Threading */
INSTANCE_COUNT - Number of helper threads possible. Set to -1 for all cores                    

/* Database */
DB_MODE - Mongo or Mock modes are available. Mock is very restricted. Use the legacy mock branch for more support
DB_CONN_STRING - Mongo connection string in mongodb://[username:password@]host1:port1/ format
DB_NAME - Name of the database that MongoDb should use for the API

/* EndUser Firmware */
FIRM_VER - Javascript object, format: { currentVersion: '', url: '', launchop: '' }

/* HTTPS */
HTTPS_MODE - Set to true to enable https
HTTPS_KEY_PATH - Https key path
HTTPS_CERT_PATH - Https certificate path
```

run using:
```
node app.js
```
or
```
npm start
```

## Important info

When attempting to register a connecting client, the API will try to look for a collection named 'keyset' by default. Please fill the database with objects that are structured like this:

```
{ KEY: 'your key goes here' }
```

There are no strict limitations on what the key can be, but it is recommended at least 128 chars long with a mix of letters/numbers to ensure security.