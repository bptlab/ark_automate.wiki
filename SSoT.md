### What do we need a SSoT for?

### How does the SSoT look like?
<details><summary>Structure explained
</summary><p>
</p></details>
<details><summary>Code example
</summary><p>
</p></details>

```
{
  "robotMetadata": {
    "robotName": "exampleRobot",
    "robotCreator": "Max Mustermann",
    "robotCollaborators": ["John Doe", "Random Person"],
    "starterId": "exampleID"
  },
  "elements": [
    {
      "generalAttributes": {
        "name": "exampleName",
        "id": "exampleID"
      },
      "rpaAttributes": {
        "application": "e.g. Excel.Files",
        "task": "e.g. Open Workbook",
        "parameters": [
          {
            "name": "Filename",
            "value": "example.xlsx",
            "requireUserInput": true
          },
          {
            "name": "Path",
            "value": "C:/example/",
            "requireUserInput": true
          }
        ],
        "outputVariable": ""
      },
      "bpmnAttributes": {
        "type": "ActivityExample",
        "position": {
          "x": "dsfw",
          "y": "sfsdc"
        },
        "predecessorId": "Id",
        "designProperties": {
          "color": "exampleColor",
          "borderColor": "exampleColor"
        }
      },
      "otherModelAttributes": {
        "type": "ActivityExample",
        "position": {
          "x": "dsfw",
          "y": "sfsdc"
        },
        "predecessorId": "Id"
      }
    },
    {
      "generalAttributes": {
        "Name": "exampleGateway",
        "Id": "exampleID"
      },
      "rpaAttributes": {},
      "bpmnAttributes": {
        "type": "GatewayExample",
        "position": {
          "x": "dsfw",
          "y": "sfsdc"
        },
        "predecessorId": "Id",
        "designProperties": {
          "color": "exampleColor",
          "borderColor": "exampleColor"
        },
        "input": "testVar",
        "cases": {
          "value1": "way1Id",
          "value2": "way2Id"
        }
      },
      "otherModelAttributes": {}
    }
  ]
}
```