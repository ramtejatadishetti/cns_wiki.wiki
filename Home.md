# Setting up CNS on local machine

Prerequisites: `JRE 1.8`, `Mysql`, `bash`, `python`, `ant`


### Obtaining Source:
Get the latest version of source from `https://github.com/ayadavumass/contextnet/archive/master.zip`



### Building from source : 

Extract to a local directory `<dir_name>`

``````

$ cd <dir_name>`

$ ant clean [deletes the previous built binaries]

$ ant jar [builds the latest version of binaries]

``````

This will create latest version of binaries in release directory, which will be created in the same directory after execution of ant jar.

### Running CNS locally : 

``````
$ python ./scripts/StartContextService.py locationSingleNodeConf <mysql_username> <mysql_password>
``````

Upon execution of this command , this will show you

`#############Context service started##############`

This will spawn one local instance of CNS listening on 127.0.0.1:8000. with information on attributes located in conf/locationSingleNodeConf/contextServiceConf/attributeInfo.txt

Any logs pertaining to CNS are available in nohup.out which is present in same directory.  

_Limitations_ : 

Currently CNS assumes Mysql is running on default port 3306. If you have Mysql configured to run on different port then you need to change the StartContextService.py which is located in scripts directory. Edit the file by replacing 3306 with the port on which mysql is running.

Also default script tries to use 8000 as the default port for CNS. If that port is not free it will throw an exception (logged in nohup.out) . If you wish to change the port you could do that by replacing 8000 with the free port in conf/locationSingleNodeConf/contextServiceConf/contextServiceNodeSetup.txt

Even though Context service started message  is shown, we need to check nohup.out file if there are any exceptions.

### Running GNS locally : 

You could get instruction on getting latest version of GNS and running GNS from here : `https://github.com/MobilityFirst/GNS/wiki/Getting-Started`

After getting the latest binaries and resolving prerequisites , you could start GNS server by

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


