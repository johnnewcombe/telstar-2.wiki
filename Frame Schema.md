# Frame Schema

## Contents

* [Introduction](home)
* [Installing Telstar](Installing Telstar)
* [Configuration Options](Configuration Options)
* [Example Content](Example Content)
* [Frames](Frames)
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

With thanks to https://www.liquid-technologies.com/online-json-to-schema-converter

    {
      "$schema": "http://json-schema.org/draft-04/schema#",
      "type": "object",
      "properties": {
        "pid": {
          "type": "object",
          "properties": {
            "page-no": {
              "type": "integer"
            },
            "frame-id": {
              "type": "string"
            }
          },
          "required": [
            "page-no",
            "frame-id"
          ]
        },
        "visible": {
          "type": "boolean"
        },
        "header-text": {
          "type": "string"
        },
        "cost": {
          "type": "integer"
        },
        "frame-type": {
          "type": "string"
        },
        "redirect": {
          "type": "object",
          "properties": {
            "page-no": {
              "type": "integer"
            },
            "frame-id": {
              "type": "string"
            }
          },
          "required": [
            "page-no",
            "frame-id"
          ]
        },
        "content": {
          "type": "object",
          "properties": {
            "data": {
              "type": "string"
            },
            "type": {
              "type": "string"
            }
          },
          "required": [
            "data",
            "type"
          ]
        },
        "title": {
          "type": "object",
          "properties": {
            "data": {
              "type": "string"
            },
            "type": {
              "type": "string"
            },
            "merge-data": {
              "type": "array",
              "items": [
                {
                  "type": "string"
                }
              ]
            }
          },
          "required": [
            "data",
            "type",
            "merge-data"
          ]
        },
        "routing-table": {
          "type": "array",
          "items": [
            {
              "type": "integer"
            },
            {
              "type": "integer"
            },
            {
              "type": "integer"
            },
            {
              "type": "integer"
            },
            {
              "type": "integer"
            },
            {
              "type": "integer"
            },
            {
              "type": "integer"
            },
            {
              "type": "integer"
            },
            {
              "type": "integer"
            },
            {
              "type": "integer"
            },
            {
              "type": "integer"
            }
          ]
        },
        "cursor": {
          "type": "boolean"
        },
        "connection": {
          "type": "object",
          "properties": {
            "address": {
              "type": "string"
            },
            "mode": {
              "type": "string"
            },
            "port": {
              "type": "integer"
            }
          },
          "required": [
            "address",
            "mode",
            "port"
          ]
        },
        "author-id": {
          "type": "string"
        },
        "response-data": {
          "type": "object",
          "properties": {
            "response-fields": {
              "type": "null"
            },
            "response-action": {
              "type": "object",
              "properties": {
                "exec": {
                  "type": "string"
                },
                "args": {
                  "type": "null"
                },
                "post-action-frame": {
                  "type": "object",
                  "properties": {
                    "page-no": {
                      "type": "integer"
                    },
                    "frame-id": {
                      "type": "string"
                    }
                  },
                  "required": [
                    "page-no",
                    "frame-id"
                  ]
                },
                "post-cancel-frame": {
                  "type": "object",
                  "properties": {
                    "page-no": {
                      "type": "integer"
                    },
                    "frame-id": {
                      "type": "string"
                    }
                  },
                  "required": [
                    "page-no",
                    "frame-id"
                  ]
                }
              },
              "required": [
                "exec",
                "args",
                "post-action-frame",
                "post-cancel-frame"
              ]
            }
          },
          "required": [
            "response-fields",
            "response-action"
          ]
        },
        "navmessage-select": {
          "type": "string"
        },
        "navmessage-notfound": {
          "type": "string"
        }
      },
      "required": [
        "pid",
        "visible",
      ]
    }