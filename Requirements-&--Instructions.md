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
node start app.js
```
or
```
npm start
```