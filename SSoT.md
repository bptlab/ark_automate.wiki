### What do we need a SSoT for?
The goal of ark is to have multiple interfaces altering/showing the same robot. For each robot there will be a BpmnModeling-Interface, a properties panel to change attributes, a view of the current .robot code and possibly many more modeling interfaces supporting other modeling languages. 
In order to achieve that we need a single-source-of-truth(SSoT) for each robot. In the SSoT all necessary information are saved so that changes can be automatically applied to every interface. 

### How is the SSoT going to be included in the product?
The SSoT itself will be stored on the server side of the product. It will support multiple use cases shown in the following image:
![](C:\Users\daniel\OneDrive\Bildung\Hasso Plattner Institut\Semester 5 HPI\BachelorProjekt\SSoT\Screenshot_SSoT.png)

### How does the SSoT look like?
<details><summary>Structure explained
</summary><p>
</p></details>
<details><summary>Conventions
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