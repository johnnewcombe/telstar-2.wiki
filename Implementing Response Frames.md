# Implementing Response Frames

## Contents

* [Introduction](home)
* [Installing Telstar](Installing Telstar)
* [Configuration Options](Configuration Options)
* [Example Content](Example Content)
* [Frames](Frames)
* [Frame Schema](Frame Schema)
* [Telstar Markup](Markup)
* [Minitel Support](Minitel)
* [Frame Routing](Routing)
* [Telesoftware](Telesoftware)
* [Telstar Viewdata Client](Telstar Viewdata Client)
* [The Telstar API](The Telstar API)
* [Managing Telstar with Portainer](Managing Telstar with Portainer)
* [Orchestrating Telstar with Docker Compose](Orchestrating Telstar with Docker Compose)
* [Orchestrating Telstar with Kubernetes](Orchestrating Telstar with Kubernetes)
* [Differences Between Version 1.x and 2.x](Version Differences)

## Introduction

Response frames are frames that can be used to present the user with a form to complete. This form can then be processed by a program external to Telstar. The results of the external program are automatically passed back to Telstar for presentation to the user etc.

## Frame Definition

The response frame has a type of _response_ (see [Frames](Frames.md))  e.g.

    "frame-type": "information",

In addition the _response-data_ and _response-action_ elements should also be completed. Below is an example of a response frame used for the Telstar weather page. 

    "response-data": {
        "response-fields": [
            {
                "vpos": 8,
                "hpos": 4,
                "required": true,
                "length": 16,
                "type": "alphanumeric",
                "auto-submit": false,
                "password": false
            }
        ],
        "response-action": {
            "exec": "/opt/telstar/volume/telstar-openweather-linux-amd64",
            "args": [
                "myopenweatherapikey"
            ],
            "post-action-frame": {
                "page-no": 290,
                "frame-id": "c"
            }
        }
    },

### response-data

The _response-data_ section above shows the definition for a single response field. This field will be presented to the user for completion at positions _vpos_, _hpos_ on the frame. The field has the _required_ attribute set to _true_ which means that it must be completed in order to continue and the field's _type_ is _alphanumeric_. Other possible field types include _numeric_ and _alpha_.

The length of the field is set at 16 which means that a maximum of 16 characters can be entered. If the _auto-submit_ had been set to _true_ then entering the 16th character would have either moved the cursor to the next field, had there been one, or in this case where there are no other fields, submit the form.

Setting _password_ to _true_ would ensure that it is not displayed on the screen as it is entered.

### response-action

The _response-action_ section of the frame definition determines what happens when the user submits the form. In the example above, the _exec_ setting causes a binary file (_telstar-openweather-linux-amd64_), stored in the containers volume directory, to be executed with a single argument (_myopenweatherapikey_). This program outputs a collection of pages in json format. Any application or script that is executed should output either a single page or multiple pages. These will get captured by Telstar and placed into temporary store.

In the case above _post-action-frame_ is set to _290b_, in this example frame 290b is output by the program _telstar-openweather-linux-amd64_ along with 290c, 290d and so on. These contain the weather forcast and are captured by Telstar and placed in temporary store. The user is then directed to 290b and is presented with the weather.

The binary file _telstar-openweather-linux-amd64_ is a custom program designed to retrieve weather information from the Openweather service. When implementing response frames this would be replaced with whatever action was required. This could be a binary program as in the above example, a python program or perhaps a bash script.


## Adding the External Program to the Container

To copy a custom program or script file to the container for use with a response frame, the following Docker copy command can be used:

    docker cp mycustomprogram mycontainername:/opt/telstar/volume

The above command assumes that the volume path is set at its default value. See [[Configuration Options]].


