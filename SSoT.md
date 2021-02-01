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
    "RobotName": "exampleRobot",
    "RobotCreator": "Max Mustermann",
    "RobotCollaborators": ["John Doe", "Random Person"],
    "StarterId": "exampleID"
  },
  "elements": [
    {
      "generalAttributes": {
        "Name": "exampleName",
        "Id": "exampleID"
      },
      "rpaAttributes": {
        "Application": "e.g. Excel.Files",
        "Task": "e.g. Open Workbook",
        "Parameters": [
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
        "OutputVariable": ""
      },
      "bpmnAttributes": {
        "Type": "ActivityExample",
        "Position": {
          "x": "dsfw",
          "y": "sfsdc"
        },
        "PredecessorId": "Id",
        "DesignProperties": {
          "Color": "exampleColor",
          "BorderColor": "exampleColor"
        }
      },
      "otherModelAttributes": {
        "Type": "ActivityExample",
        "Position": {
          "x": "dsfw",
          "y": "sfsdc"
        },
        "PredecessorId": "Id"
      }
    },
    {
      "generalAttributes": {
        "Name": "exampleGateway",
        "Id": "exampleID"
      },
      "rpaAttributes": {},
      "bpmnAttributes": {
        "Type": "GatewayExample",
        "Position": {
          "x": "dsfw",
          "y": "sfsdc"
        },
        "PredecessorId": "Id",
        "DesignProperties": {
          "Color": "exampleColor",
          "BorderColor": "exampleColor"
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