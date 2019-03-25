## Required software:

* NodeJS 10.x
* npm
* MongoDB

## Instructions

To run, download the repository, then in the same directory as package.json, run the following:

```
npm install
```

modify the configuration file named under "/cfg/configure.js" with the desired values

```java
/* Network */
PORT_NUM 
BIND_IP              

/* Threading */
INSTANCE_COUNT                    

/* Database */
DB_MODE
DB_CONN_STRING 
DB_NAME

/* EndUser Firmware */
FIRM_VER

/* HTTPS */
HTTPS_MODE
HTTPS_KEY_PATH
HTTPS_CERT_PATH
```