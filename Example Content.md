# Example Content

## Contents

* [Introduction](home)
* [Installing Telstar](Installing Telstar)
* [Configuration Options](Configuration Options)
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

## Creating Example Content

When starting the Telstar server, the following switch can be used to generate system pages and example content.

    --init

This switch will add the following frames to the system, this represents a minimal system with some engineering pages and example gateway pages.

      0a Redirect Page to 9a
      9a Engineering Menu
     99a Entry Page
     90a Exit Page
     93a System Info Page
    990a Login Page
     91a Test Card Page
     92a Don’t Panic Test Card Page
     97a Contact Details
    601a Gateway Page To Adventure
    602a Gateway Page To CCL4
    603a Gateway Page To NXTEL
    604a Gateway Page To TeeFax

The switch following switch creates the system pages but not the example content.

    --init-system-pages