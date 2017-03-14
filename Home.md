# Setting up CNS on local machine

Prerequisites: `JRE 1.8`, `Mysql`, `bash`, `python`, `ant`


### Obtaining Source:

Get the latest version of source using git.

``````
$ git clone https://github.com/ayadavumass/contextnet.git

``````

### Building from source : 


``````

$ cd contextnet

$ ant clean

$ ant jar

``````

This will create latest version of binaries in release directory, which is created in the same directory.

### Running CNS locally : 

Start Mysql server on the default port 3306.

CNS takes 8000 as default port for listening using attributes mentioned in config file (location : `contextnet/locationSingleNodeConf/contextServiceConf/attributeInfo.txt`).

Start a single node CNS instance as :

``````
$ python ./scripts/StartContextService.py locationSingleNodeConf
``````
After which user will be prompted for mysql username & password.
Any logs pertaining to CNS are available in nohup.out which is present in same directory.  

### Running GNS locally : 

Get the latest version of GNS.
``````
$ git clone https://github.com/MobilityFirst/GNS.git
``````

Build GNS from source.
`https://github.com/MobilityFirst/GNS/wiki/Building-from-source`

After building GNS from source , you could start GNS server by

``````
$ bin/gpServer.sh -DgigapaxosConfig=conf/gnsserver.1localCS.properties restart all
``````

### Running application on GNS & CNS

One of the scripts in GNS has a simple application which does  : 
 
-- Creates an account GUID in GNS.

-- Issues a search query to CNS, which specifies a geofence.

-- Updates the account GUID's location in GNS to fall within the geofence.

-- Receives a trigger from CNS indicating that the GUID has moved into the geofence.

-- Updates the account GUID's location in GNS to fall outside the geofence.

-- Receives a trigger from CNS indicating that the GUID has moved out of the geofence.

You could execute this by running
``````
$ bin/gpClient.sh edu.umass.cs.contextservice.integration.examples.ContextServiceExample 127.0.0.1 8000
``````

where 127.0.0.1:8000 is the address on which CNS is listening.

### Stopping GNS & CNS 
Stopping GNS

In directory where you have downloaded GNS,
``````
$ bin/gpServer.sh -DgigapaxosConfig=conf/gnsserver.1localCS.properties stop all
``````

Stopping CNS

In directory where you have downloaded CNS
``````
$ python ./scripts/StopContextService.py
``````


