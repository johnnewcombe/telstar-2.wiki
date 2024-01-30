# Frames

## Contents

* [Introduction](home)
* [Installing Telstar](Installing Telstar)
* [Configuration Options](Configuration Options)
* [Example Content](Example Content)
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

## Introduction

As is typical with interactive videotex systems, pages are numbered from 0 to 999999999 and consist of one or more frames with the suffix a-z, for example the first frame for page 200 would be 200a, the second 200b and so on (see _Routing]]) for more details). These frames are stored within TELSTAR's database as _JSON_ objects (see https://www.json.org/) and uploaded to Telstar using a simple command line utility.

The Telstar utility program simply interacts with the Telstar API which is a restful API. This can be used directly by any software making it simple to programitically manage pages and routing information.

Frames are defined in JSON. The simplest frame that can be viewed on TELSTAR would be as follows. This would create a simple information frame with some flashing content. In this example [Markup](Markup.md) has been used within the content, however, other content types can be used including edi.tf urls, see below.

    {
      "pid": {
        "page-no": 101,
        "frame-id": "a"
      },
      "visible": true,
      "content": {
        "data": "[D]This is page[F]101a",
         "type": "markup"
      }
    }

Shown below is a more complete example of a JSON defined frame. With this particular frame, the actual viewdata content has been created using the editor at http://edit.tf, this can be seen in the _content.data_ and _content.type_ keys. Both the edit.tf and zxnet (https://zxnet.co.uk/teletext/editor/) editors are supported. The example below is a simple information page with some simple routing (see [Routing](Routing.md)). Clicking the _content.data_ link, or pasteing the value into a browser will show the page and allow it to be edited. It is not necessary to use the http://edit.tf editor, this is just one possible option.

    {
      "pid": {
        "page-no": 0,
        "frame-id": "a"
      },
      "visible": true,
      "frame-type": "information",
      "content": {
        "data": "http://edit.tf/#0:QIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQMMKAbNw6dyCTuyZfCBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgKJEiRIkSJEiRIkSJEiRIkSJEiRIkSJEiRIkSJEiRIkSJEiRAxQR4s6LSgzEEmdUi0otOogkzo0-lNg1JM-cCg8unNYgQIASBBj67OnXllWIMu7pl5dMOndty7uixBoy4dnTQsQIECBAgBIEHfLh2dNCDDuyINmnNl59POzKuQIECBAgQIECBAgQIECBAyQTotemggzoiCvFg1JEWkCnYemnfuw7EGHdkQIECBAgQIASBBp3dMvLdh6ad-7DsQbsvfmgw7siDvlw9NGXkuQIECBAgQM0EKrTkzotOmgkzo0-lNg1JM-cCh79vDDu8oMO7IgQIECAEgQYuvPTuy8-aDdl781wM6EjVKcVBMw9MvPogoctOPLzQIEDRBHn1otKdNizqiCTOjT6U2DUkz5wKlvw5OaxByw6dixAgBIEGHdkQUMPLZpw7cu7ouQIECBAgQIECBAgQIECBAgQIECBA2QR4NSLXg2UFOLSrSYcWmCnWKkWYsQVIsWNBsLEEOHMaIASBBh3ZEHTRlQQ9-zfz54diCHh7ZUGHJ2y7unXllXIECBAgQN0EifMkxINmmCqcsPbLsQYd2RBI37NOTD5QbsvfmuQIECBA4CHQc2TDpT50WogcMGCAScgoOnLTi69MqDpvQdNGnmgQIAaBBzy8u2nHlQd9PTQgqZdmXnvzdO-HllQYd2RBt38sq5AgQOQ0yfHQT40ZYgp2adSLNQSZ0aegTIKkWnUQUIMeLTQIECAokSJEiRIkSJEiRIkSJEiRIkSJEiRIkSJEiRIkSJEiRIkSJEFeLBqSItJBGn0osODTqIBIM6EQIEFDDnyoFTJywvoECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECA",
        "type": "edit.tf"
      },
      "routing-table": [0,1,11,3,400,5,6,7,800,9,0],
      "cursor": false,
    }

## Adding Frames to the System

Frames can be added to the system using [the Telstar API](The Telstar API.md).

The Telstar API, in conjunction with the cross platform Telstar Util software, provides a simple method of creating and managing pages.

The API can be used to retrieve and update frames and configuring routing. The API is a restful API that uses the GET, PUT, POST and DELETE HTTP methods and as such can be used from any application.

Data is passed to and from the API in JSON format, making the system very simple to use in any programming language. The whole API could be used without any programming at all by using a command line utility such as CURL.

_Further details of the Telstar API can be found in the section [The Telstar API](The Telstar API.md)._

## Adding Content with the Edit.tf editor

There are several ways to add content to a page. One of the easiest is to create the page in an editor such as http://edit.tf.

The JSON file would look something like the one showm below. Note that the content type is set to editf and the content data contains the edit.tf url.

    {
        "pid": {
            "page-no": 101,
            "frame-id": "a"
        },
        "visible": true,
        "frame-type": "information",
        "content": {
            "data": "http://edit.tf/#0:QIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQICn_OmTJkSJApUqVKlSpUlcHApiTJkyZEiRIkyZMmTIkSJFmKf3JX58____RBg-fPnzog__2iBBo-fNX9qgQcOHDh8-fGiAp_zFf______2v7_____7X___oEGr__Qa0ur_________QoCn9ywK__6D__a__7dH__tf___1QIv_9AiQIkaPX_bo0aMpiKf_-Yr__oP_9r__tUH_-1____9og__yjnz5cldX9qUc-fPkp__uSv_-g__2v_-1Qf_7X__aIv____KZv_dIV__2pTN___yn__mK___z__a____5__tf_9qgVf__8o5_vWJX__alHP___Kf_7kr____6dBr_____-h__2qBBr__ymbPnSFf69CUzf__8pnz5iq9ejRoECBWvXr0KBGjQYOHBHz4cECBAgwcCily7__yqDhw4ePnzogQeP7RAg0fPiBB___9X___QYPH___-sCmb__KoP________3B__tUCDV__tUH___1f36XB-_______KOf_8qgRo__9B__v9X___QINX___Qav__B8-NNX_-jR___8pm__ymYrq______h_odX9qg1f___7q__9X_-h1f_5TBgwYM37__KOSur-_Ro0Pr_8_f_qDV_b___r__1f_6D___lFKlSpUu__8pmK_v7VAgwf______tNX9r______V__oP__-gQaPnwpm__yqDB__tUCD__QIEG___1f2qL____9X_-g____z5-__ymb__KoNX_-lQKl6VAgQav6_V__oNf___1f2qBX_____9-hKOf_8qgVJ0JRw4cOPLkqiQoESNGgVL0aFEjQoECJGjRoymDNm__ymTJkzZv3_____-3bt27du3Thw8efPnz58-fPnz58-fP___QIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECA",
            "type": "edit.tf"
        }    
    }

## Adding Content using Markup

Content can be added directly to the JSON file using a very simple markup. For example consider the following frame definition.

    {
        "pid": {
            "page-no": 101,
            "frame-id": "a"
        },
        "visible": true,
        "frame-type": "information",
        "title": {
            "data": "[D]Welcome\r\n\r\n",
            "type": "markup"
        },
        "content": {
            "data": "[Y]Hello[C]Telstar[M]World",
            "type": "markup"
        }
    }

This frame uses markup in the title and the content, The title is specified as [D]ouble height and the three words used in the content are coloured yellow, cyan and magenta respectively.

Full details of markup can be found in the [Markup](Markup.md) section.

# Complete Frame Description

The frame below is a standard information page from the TELSTAR system shown in its JSON format. It represents the first frame of page 9. Taking this frame as an example, a description of the fields and their meaning is decribed below.

_The full json schema can be found [here](Frame Schema.md)._

     {
    	"pid": {
    		"page-no": 9,
    		"frame-id": "a"
        },
        "visible": true,
        "header-text": "",
        "cost": 0,
        "frame-type": "information",
        "redirect": {
            "page-no": 0,
            "frame-id": ""
        },
        "content": {
            "data": "https://edit.tf/#0:QIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgc4UCBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQICixYsWLFixYsWLFixYsWLFixYsWLFixYsWLFixYsWLFixYgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAxQIIs6PJnRYtKTOjoKkWnUQUIMeLTQIECBAgQIECBAgQIEDRAgp2adSLNQSZ0aegQIECBAgQIECBAgQIECBAgQIECBAgQNkCCPBqRa8GygpxaVaTDi00CBAgQIECBAgQIECBAgQIECBA4QIIc-dUgw6iCJFqQZMymgQIECBAgQIECBAgQIECBAgQIEDlAgmT46CfOQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQMECCZPjoJ8aMgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQICixYsWLFixYsWLFixYsWLFixYsWLFixYsWLFixYsWLFixYgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECAFUQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgBVAMUNMQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIAVQDFDTAlMPUQIECBAgQIECBAgQIECBAgQIECBAgQIECAFUAxQ0wJTD1A0EHSQIECBAgQIECBAgQIECBAgQIECBAgQIECANMCUw9QNBB0kCBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECAPUDQQdJAgQIECBAgQIECBAgQIECAosWLFixYsWLFixYsQIECAHSQIECAosWLFixYsWLFixYsWIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECA",
            "type": "edit.tf'
        },
        "title": {
            "data": "",
            "type": "",
            "merge-data": []
        },
        "routing-table": [
            90,
            91,
            92,
            93,
            94,
            95,
            96,
            97,
            98,
            990,
            0
        ],
        "cursor": false,
        "connection": {
            "address": "",
            "mode": "",
            "port": 0
        },
        "author-id": "",
        "response-data": {
            "responses": null,
            "response-action": {
                "exec": "",
                "args": null,
                "post-action-frame": {
                    "page-no": 0,
                    "frame-id": ""
                },
                "post-cancel-frame": {
                    "page-no": 0,
                    "frame-id": ""
                }
            }
        },
        "navmessage-select": "[B][n][Y]Select item or[W]*page# : [_+]",
        "navmessage-notfound": "[B][n][Y]Page not Found :[W]"
    }

### pid

Specifies the page number and frame id for the frame.

    	"pid": {
    		"page-no": 9,
    		"frame-id": "a"
        },

### visible

When set to false, the frame will not be accessible and will return the _not found_ system message to the user if an attempt is made to access it.

      "visible": true,

### header-text

Allows the default header text to be ovwerridden at frame level. If this is left blank the default header will be used, see configuration.

      "header-text": "[Y]MICRONETn 800 (C)",

### cost

      "cost": 0,

### frame-type

The API supports the following frame types _initial_, _mainindex_, _information_, _exit_, _gateway_, _test_ and _response_.

      "frame-type": "information",

* __initial__: This frame type is used on the start page, see [Configuration Options](Configuration Options.md). Typically only one of these frames would exist within a system.
* __mainindex__: This frame type is used on the main index page. , see [Configuration Options](Configuration Options.md). Only one of these frames should exist within a system.
* __information__: This frame type is used for all normal content frames.
* __exit__: This frame type is used for an exit page, any number of exit pages can be defined. When an exit page is rendered it will close the connection.
* __gateway__: This page type is used to define a gateway page and is used in conjunction with the connection element (see below).
* __test__: This page type indicates a test page and prevents navigation and system messages from being shown. this is typically used for frames that need to use the whole display such as 'test cards' etc.
* __telesoftware__: Telesoftware frames (see [Telesoftware](Telesoftware.md)).
* __response__: This frame type is used for response frames. See [Implementing Response Frames](Implementing Response Frames.md).
* __system__: Reserved for use internally.
* __exception__: Reserved for use internally.

### redirect
 
If set it simply means that the user is redirected to the specified frame. This can be a useful alternative form of navigation to the routing table.

        "redirect": {
            "page-no": 9,
            "frame-id": "a"
        },

The following is an example of a complete redirect page.

    {
        "PID": {
            "page-no": 2,
            "frame-id": "a"
        },
        "redirect": {
            "page-no": 11,
            "frame-id": "a"
        },
        "visible": true
    }

### content

These elements define the content. The example below shows the content.type to be an edit.tf url. The available types are shown below.

        "content": {
            "data": "https://edit.tf/#0:QIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgc4UCBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQICixYsWLFixYsWLFixYsWLFixYsWLFixYsWLFixYsWLFixYgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAxQIIs6PJnRYtKTOjoKkWnUQUIMeLTQIECBAgQIECBAgQIEDRAgp2adSLNQSZ0aegQIECBAgQIECBAgQIECBAgQIECBAgQNkCCPBqRa8GygpxaVaTDi00CBAgQIECBAgQIECBAgQIECBA4QIIc-dUgw6iCJFqQZMymgQIECBAgQIECBAgQIECBAgQIEDlAgmT46CfOQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQMECCZPjoJ8aMgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQICixYsWLFixYsWLFixYsWLFixYsWLFixYsWLFixYsWLFixYgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECAFUQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgBVAMUNMQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIAVQDFDTAlMPUQIECBAgQIECBAgQIECBAgQIECBAgQIECAFUAxQ0wJTD1A0EHSQIECBAgQIECBAgQIECBAgQIECBAgQIECANMCUw9QNBB0kCBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECAPUDQQdJAgQIECBAgQIECBAgQIECAosWLFixYsWLFixYsQIECAHSQIECAosWLFixYsWLFixYsWIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECA",
            "type": "edit.tf'
        },

Content types:

* __zxnet__: If set, then the content will be treated as an zxnet editor url. This is converted to RawV before being rendered.
* __edit.tf__: If set, then the content will be treated as an edit.tf url. This is converted to RawV before being rendered.
* __markup__: If set, then the content will be treated as _markup_ content. Full details of _markup_ can be found in the section [Markup](Markup.md)
* __rawV__: If set, then the content will be treated as raw videotex data. This is 7bit (00-7F) videotex format with control chars between 00-1F and escaped codes for alpha and graphic attributes. Ideally rows should have any trailing spaces removed and replaced with with a CR/LF combination. This will be rendered as is.
* __rawT__: If set, then the content will be treated as raw teletex data. This is a 24 x 40 block of 7 bits chars (960 chars) in Teletext format (range 00-7F). This format is used internally when manipulating page data. It will be converted to RawV before being rendered.

### title

This sets the title of the page. In many cases this may be left blank with all of the content specified in the _content_ section (see above) however, the _title_ section gives additional flexibility when creating frames.

Values for _title-type_ are the same as defined for the content section, however, if the type _edit-tf_ is used then only the first four (default) lines of the edit.tf defined page are used. 

Separating title from content in this way allows logos and header sections to be created for the title whilst using markup for the main content or visa-versa. 

#### Example 1

In this example the fields are blank meaning that only the data in the _content_ section is displayed.

        "title": {
            "data": "",
            "type": "",
            "merge-data": []
        },

#### Example 2

In this example, the top 4 lines of the edit.tf content is displayed at the top of the page.

        "title": {
            "data": "https://edit.tf/#0:QIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECAvobotqBX__oECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIC_9AgQIEGv-gQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgL_0Cj4kQav6BAgQIECBAgQIECBAgQIECBAgQIECBAgQIECAuq64P6Dx__oECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECA",
            "type": "edit.tf",
            "merge-data": []
        },

To take the top 5 lines, the _type_ field can be extended as follows.

            "type": "edit.tf,5"

Note that this extended form of _type_ only applies to edit.tf types.

#### Example 3

The merge data field can be used to add _layers_ of markup data to the title area. For example the example above shows the Guardian logo. To add some alphagraphics text to this, an additional layer could be used e.g.

        "title": {
            "data": "https://edit.tf/#0:QIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECAvobotqBX__oECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIC_9AgQIEGv-gQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgL_0Cj4kQav6BAgQIECBAgQIECBAgQIECBAgQIECBAgQIECAuq64P6Dx__oECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECBAgQIECA",
            "type": "edit.tf,5",
            "merge-data": [
                "[w[             UK News]]"
            ]
        },

Note that any number of layers can be added, however, the merge layer must be defined as markup.

### routing table

The routing table defines which pages are navigated to when a user presses a key whilst viewing the frame. The table has 11 entries with the first 10 representing the keys 0-9, the final entry refers to the _hash_ (return) key.

The example below shows the default routing table for frame 9a. If the user is viewing this frame and presses 1 the frame 91a will be loaded, assuming it exists. Pressing the _hash_ (return) key will take the user back to frame 0a, the main index.

        "routing-table": [
            90,
            91,
            92,
            93,
            94,
            95,
            96,
            97,
            98,
            99,
            0
        ],

### cursor

This element determines whether a cursor is shown on the page. Typically a cursor would only be shown on response frames.

        "cursor": false,
        
### connection

This elements specifies the connection object used for gateway pages.

        "connection": {
            "address": "fish.ccl4.org",
            "mode": "viewdata",
            "port": 23
        },

The values for _address and port_ represent the endpoint of the system being accessed and the value for _mode_ determines how the system is accessed, the options are:

    viewdata
    full_duplex
    full_duplex_no_echo


### author-id

This is an optional field that can be used to indicate the author of the page or other source.

        "author-id": "john",

### response-data

These fields should be used when the frame type is set to be a _response-frame_. 

There are two main sections, _response-data_ and _response-action_. Below is an example of a response frame used for the Telstar weather page. The frame is created in the normal way using _markup_ or _edit.tf_. In this example the text _Town/Cty_ has been positioned near the centre of the page. Immediately to the right of this is a field for the user to enter either a Town or City, the _response-data_ section defines that field. Once the user submits the frame the section _response-action_ determines what happens. In the example here a binary file (_telstar-openweather-linux-amd64_), stored in the containers volume directory is executed with a single argument (_myopenweatherapikey_). Note that the _post-action-frame_ is set to 290b, in this example frame 290b is dynamically generated by the binary file _telstar-openweather-linux-amd64_ and contains the weather forecast.

Full details of how to implement response frames are detailed in the section [Implementing Response Frames](Implementing Response Frames.md).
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

### navmessage-select

Allows the _navigation_ system message to be customised at frame level. In most cases this can be left blank in order that the system default is used instead, see [Configuration Options](Configuration Options.md).

        "navmessage-select": "[B][n][Y]Select item or[W]*page# : [_+]",

### navmessage-notfound

Allows the _not found_ system message to be customised at frame level. In most cases this can be left blank in order that the system default is used instead, see [Configuration Options](Configuration Options.md).

        "navmessage-notfound": "[B][n][Y]Page not Found :[W]"
