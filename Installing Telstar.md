# Installing Telstar

## Contents

* [Introduction](home)
* [Configuration Options](Configuration Options)
* [Example Content](Example Content)
* [Frames](Frames)
* [Frame Schema](Frame Schema)
* [Telstar Markup](Markup)
* [Implementing Response Frames](Implementing Response Frames)
* [Minitel Support](Minitel)
* [Frame Routing](Routing)
* [Telesoftware](Telesoftware)
* [Telstar Viewdata Client](Telstar Viewdata Client)
* [The Telstar API](The Telstar API)
* [Managing Telstar with Portainer](Managing Telstar with Portainer)
* [Orchestrating Telstar with Docker Compose](Orchestrating Telstar with Docker Compose)
* [Orchestrating Telstar with Kubernetes](Orchestrating Telstar with Kubernetes)
* [Differences Between Version 1.x and 2.x](Version Differences)

## Pull the Images and Run the Containers

It is highly recommended that the Stacks feature of Portainer, inconjunction with a compose file is used to install and manage Telstar. But to get started quickly the following docker commands can be used. See [Managing Telstar with Portainer](Managing Telstar with Portainer.md) and [Orchestrating Telstar with Docker Compose](Orchestrating Telstar with Docker Compose.md).

Pull the required images as follows (example shows amd64 image, see https://hub.docker.com/repository/docker/johnnewcombe/telstar/tags?page=1&ordering=last_updated) for the latest version for your architecture.

    $ docker pull johnnewcombe/telstar:amd64-2.0-RC3.23 .
    $ docker pull mongo

_Please note that the tag used with the official mongo image may need to be set to the system architecture that is to be used. Please see https://hub.docker.com/_/mongo.//

Start the _mongodb_ container and connect it to the previously created network using the command below.

_Please note that the '--name' parameter is important as it is used as part of the database connection string from the TELSTAR container._

    $ docker run --name telstar-mongo --network telstar-network -v mongo-volume:/data/db -d -e MONGO_INITDB_ROOT_USERNAME=mongoadmin -e MONGO_INITDB_ROOT_PASSWORD=secret mongo

The Docker _run_ command can be used to start the Telstar container and connect it to the previously created network. Note that in the example below the internal port is specified as 6512 and that this is mapped to the same port on the host system. This is also specified at the end of the command to inform TELSTAR that this is the port to listen on.

    $ docker run --rm -d --name telstar-server --network telstar-network -p 6512:6512 -v telstar-volume:/opt/telstar/volume johnnewcombe/telstar:amd64-2.0-RC3.23 server --port=6512

In order to add some example content to the system, the _init_ parameter can be used as in the example below.

    $ docker run --rm -d --name telstar-server --network telstar-network -p 6512:6512 -v telstar-volume:/opt/telstar/volume johnnewcombe/telstar:amd64-2.0-RC3.23 server --port=6512 --init

If the _--init_ switch is used as in the example above, the service will be running with some example content (see [Example Content](Example Content.md)) and can be accessed using a suitable client.

In order to add additional content to the system the Telstar API can be used, this can be started as follows (see [the Telstar API](The Telstar API.md) for mor details).

    docker run --rm -d --name telstar-api --network telstar-network -p 8011:8011 -e TELSTAR_API_USERID=2222222222 -e TELSTAR_API_PASSWORD=1234 -e TELSTAR_COOKIE_SECRET=b6c7a826-96d6-4f45-88c4-3cf27cc2c647 johnnewcombe/telstar:amd64-2.0-RC3.23 api --port 8001 --init

The simplest way to test the system from a desktop machine is to use the [Telstar Viewdata Client](Telstar Viewdata Client.md) alternatively Telnet can be used. TELSTAR is not a Telnet application but telnet can be used to provide a _sanity check_ e.g.

    $ telnet <ip-of-docker-host> <port-used-for-telstar>

If the system is working, a display similar to the following would be shown.

    Connected to glasstty.com.
    Escape character is '^]'.


    20201128T1316Z
    L             TE
     ST
    Welcome

    $$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$
             Welcome to theTELSTAR
               videotex service.

         You are connected toELIOT.
    $$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$
    ...

The screen looks a little garbled simply because TELSTAR is a videotex application not a Telnet application.
