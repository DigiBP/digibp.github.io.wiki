This getting-started illustrates how service integration can be realized with Camunda and the help of Postman without touching Java.

This service integration guide is a follow-up of the [Workflow Getting Started](Getting-Started-Workflow) guide.

> This guide relies on the previous configured settings, as part of the [Workflow Getting Started](Getting-Started-Workflow) guide, such as the Camunda Modeler and a running instantiation of the [`digibp-camunda-template`](https://github.com/DigiBP/digibp-camunda-template) locally (on-premise) or remotely (cloud).

#### Contents:
- [Pre-requisite: Camunda Modeler Templates and Postman](#pre-requisite-camunda-modeler-templates-and-postman)
    - [Camunda Modeler Templates](#camunda-modeler-templates)
    - [Postman](#postman)
- [1. Modelling the Workflow](#1-modelling-the-workflow)
- [2. Integration Engineering and Testing](#2-integration-engineering-and-testing)
    - [Echo-Endpoint](#echo-endpoint)
- [3. Service Integration](#3-service-integration)
- [Echo Endpoint on PutsReq](#echo-endpoint-on-putsreq)
- [References / Links](#references-links)

## Pre-requisite: Camunda Modeler Templates and Postman

You may need to install and configure two artefacts, which are the Camunda Modeler Templates and Postman, for running this tutorial.

### Camunda Modeler Templates

Element templates allow you create pre-defined configurations for BPMN elements such as service and user tasks <sup name="ref1r">[1](#ref1)</sup>. Once applied via the properties panel they provide configured custom inputs to the user.

The `digibp-camunda-template` [repository on GitHub](https://github.com/DigiBP/digibp-camunda-template) contains pre-defined Camunda Modeler element templates for the REST-based service integration as shown here:

![](https://digibp.github.io/images/wiki/2018-04-05_15h23_48.png)

You may copy the [`.camunda/element-templates` folder](https://github.com/DigiBP/digibp-camunda-template/tree/master/modelling/.camunda/element-templates) and its [`DigiBP-Templates.json` files/content](https://github.com/DigiBP/digibp-camunda-template/blob/master/modelling/.camunda/element-templates/DigiBP-Templates.json) by considering the following two options:

#### Option A: Local Template Discovery (recommended)
For local template discovery (recommended option), copy or create a `.camunda/element-templates` folder relative in the directory or any parent directory of the diagrams you are editing.

#### Option B: Global Template Discovery
For global template discovery (alternative option), you may have to create the resources and element-templates folders:
- On Windows use the `%APPDATA%/camunda-modeler/resources/element-templates` folder.
- On Mac, add a JSON file to the folder `~/Library/Application Support/camunda-modeler/resources/element-templates`

### Postman

It is strongly recommended, to engineer and test a REST API service integration prior integrating it into an executable process or case model. Therefore, this guide is going to illustrate how the engineering and testing can be done using the API development environment Postman.

You can download Postman from here: https://www.getpostman.com/apps

## 1. Modelling the Workflow

The goal is to model a very basic BPMN model, called echo-process, illustrating how service integration can be realised as animated here:

[![](https://digibp.github.io/images/wiki/2018-04-05_21h42.gif)](https://digibp.github.io/images/wiki/2018-04-05_21h42.gif)

Try to model the echo-process including process variables (form fields) using the Camunda modeler as shown here:

[![](https://digibp.github.io/images/wiki/2018-04-05_20h34.gif)](https://digibp.github.io/images/wiki/2018-04-05_20h34.gif)

On the start event `Echo requested` you may define three workflow variables:

```XML
<camunda:formData businessKey="businessKey">
    <camunda:formField id="processVariableA" label="Process Variable A" type="string" defaultValue="Data A" />
    <camunda:formField id="processVariableB" label="Process Variable B" type="string" defaultValue="Data B" />
    <camunda:formField id="businessKey" label="Business Key" type="string" defaultValue="case-001" />
</camunda:formData>
```

The service task `Receive echo` can be implemented using a place holder for the moment:

```XML
<bpmn:serviceTask camunda:expression="${true}"></bpmn:serviceTask>
```

Besides, you may reuse the process variables in the `Inspect echo` user task:

```XML
<camunda:formField id="processVariableA" label="Process Variable A" type="string">
    <camunda:validation>
        <camunda:constraint name="readonly" config="true" />
    </camunda:validation>
</camunda:formField>
<camunda:formField id="processVariableB" label="Process Variable B" type="string">
    <camunda:validation>
        <camunda:constraint name="readonly" config="true" />
    </camunda:validation>
</camunda:formField>
```

And finally, you define the `Echo inspected` end event.

## 2. Integration Engineering and Testing

[![Run Exercise in Postman](https://img.shields.io/badge/Run%20Exercise%20in-Postman-F47023.svg?longCache=true)](https://app.getpostman.com/run-collection/fc981c033de9b22ce8db#?env%5BCamunda%5D=W3siZW5hYmxlZCI6dHJ1ZSwia2V5IjoiY2FtdW5kYSIsInZhbHVlIjoidmFyIGV4ZWN1dGlvbj1uZXcgY2xhc3N7Y29uc3RydWN0b3IoKXt0aGlzLmRhdGE9bmV3IE1hcH1nZXRQcm9jZXNzSW5zdGFuY2VJZCgpe3JldHVybiBudWxsPT10aGlzLnByb2Nlc3NJbnN0YW5jZUlkJiYodGhpcy5wcm9jZXNzSW5zdGFuY2VJZD1NYXRoLmZsb29yKDY1NTM2KigxK01hdGgucmFuZG9tKCkpKSksdGhpcy5wcm9jZXNzSW5zdGFuY2VJZH1zZXRQcm9jZXNzSW5zdGFuY2VJZChiKXtudWxsPT10aGlzLnByb2Nlc3NJbnN0YW5jZUlkP3RoaXMucHJvY2Vzc0luc3RhbmNlSWQ9Yjpjb25zb2xlLmVycm9yKFwiSW5pdCBwcm9jZXNzIGluc3RhbmNlIGlkIG9ubHkgb25jZVwiKX1nZXRCdXNpbmVzc0tleSgpe3JldHVybiBudWxsPT10aGlzLnByb2Nlc3NCdXNpbmVzc0tleSYmKHRoaXMucHJvY2Vzc0J1c2luZXNzS2V5PU1hdGguZmxvb3IoNjU1MzYqKDErTWF0aC5yYW5kb20oKSkpKSx0aGlzLnByb2Nlc3NCdXNpbmVzc0tleX1zZXRCdXNpbmVzc0tleShiKXtudWxsPT10aGlzLnByb2Nlc3NCdXNpbmVzc0tleT90aGlzLnByb2Nlc3NCdXNpbmVzc0tleT1iOmNvbnNvbGUuZXJyb3IoXCJJbml0IHByb2Nlc3MgYnVzaW5lc3Mga2V5IG9ubHkgb25jZVwiKX19LHBheWxvYWQ9bmV3IGNsYXNze3NldChiKXt0aGlzLmJvZHk9YixwbS52YXJpYWJsZXMuc2V0KFwicGF5bG9hZFwiLGIpfX07aWYocG0ucmVzcG9uc2Upe3RyeXt2YXIgcmVzcG9uc2U9SlNPTi5zdHJpbmdpZnkocG0ucmVzcG9uc2UuanNvbigpKX1jYXRjaChhKXt2YXIgcmVzcG9uc2U9SlNPTi5zdHJpbmdpZnkoXCJpbnZhbGlkIGpzb25cIil9dmFyIHN0YXR1c0NvZGU9cG0ucmVzcG9uc2UuY29kZX0iLCJ0eXBlIjoidGV4dCJ9XQ==)

> You may have to close Postman first.

### Echo-Endpoint
**URL**: [`https://www.putsreq.com/AnfG0hKuA9sNHqEIp6hf`](https://www.putsreq.com/AnfG0hKuA9sNHqEIp6hf)

**Method:** `POST`

**Sample Request**  • *Header:* `Content-Type: application/json` • *Body:*

```JSON
{
    "variableA": "Data A",
    "variableB": "Data B",
    "businessKey": "case-001"
}
```
  
**Success Response**  • *Code:* `200 OK` • *Sample Body:*

```JSON
{
    "variableA": "Data A ECHO!!!",
    "variableB": "Data B ECHO!!!",
    "businessKey": "case-001"
}
```

**Error Response** • *Code:* `404 UNAUTHORIZED`

**Sample Call:**

```bash
curl -X POST \
  https://putsreq.com/AnfG0hKuA9sNHqEIp6hf \
  -H 'Content-Type: application/json' \
  -d '{
        "variableA": "Data A",
        "variableB": "Data B",
        "businessKey": "case-001"
      }'
```


- [ ] First Echo Engineering in Postman
- [ ] Pre-request script
- [ ] Using Test Scripts

[![Run Solution in Postman](https://img.shields.io/badge/Run%20Solution%20in-Postman-F47023.svg?longCache=true)](https://app.getpostman.com/run-collection/d817a87add491220b418#?env%5BCamunda%5D=W3siZW5hYmxlZCI6dHJ1ZSwia2V5IjoiY2FtdW5kYSIsInZhbHVlIjoidmFyIGV4ZWN1dGlvbj1uZXcgY2xhc3N7Y29uc3RydWN0b3IoKXt0aGlzLmRhdGE9bmV3IE1hcH1nZXRQcm9jZXNzSW5zdGFuY2VJZCgpe3JldHVybiBudWxsPT10aGlzLnByb2Nlc3NJbnN0YW5jZUlkJiYodGhpcy5wcm9jZXNzSW5zdGFuY2VJZD1NYXRoLmZsb29yKDY1NTM2KigxK01hdGgucmFuZG9tKCkpKSksdGhpcy5wcm9jZXNzSW5zdGFuY2VJZH1zZXRQcm9jZXNzSW5zdGFuY2VJZChiKXtudWxsPT10aGlzLnByb2Nlc3NJbnN0YW5jZUlkP3RoaXMucHJvY2Vzc0luc3RhbmNlSWQ9Yjpjb25zb2xlLmVycm9yKFwiSW5pdCBwcm9jZXNzIGluc3RhbmNlIGlkIG9ubHkgb25jZVwiKX1nZXRCdXNpbmVzc0tleSgpe3JldHVybiBudWxsPT10aGlzLnByb2Nlc3NCdXNpbmVzc0tleSYmKHRoaXMucHJvY2Vzc0J1c2luZXNzS2V5PU1hdGguZmxvb3IoNjU1MzYqKDErTWF0aC5yYW5kb20oKSkpKSx0aGlzLnByb2Nlc3NCdXNpbmVzc0tleX1zZXRCdXNpbmVzc0tleShiKXtudWxsPT10aGlzLnByb2Nlc3NCdXNpbmVzc0tleT90aGlzLnByb2Nlc3NCdXNpbmVzc0tleT1iOmNvbnNvbGUuZXJyb3IoXCJJbml0IHByb2Nlc3MgYnVzaW5lc3Mga2V5IG9ubHkgb25jZVwiKX19LHBheWxvYWQ9bmV3IGNsYXNze3NldChiKXt0aGlzLmJvZHk9YixwbS52YXJpYWJsZXMuc2V0KFwicGF5bG9hZFwiLGIpfX07aWYocG0ucmVzcG9uc2Upe3RyeXt2YXIgcmVzcG9uc2U9SlNPTi5zdHJpbmdpZnkocG0ucmVzcG9uc2UuanNvbigpKX1jYXRjaChhKXt2YXIgcmVzcG9uc2U9SlNPTi5zdHJpbmdpZnkoXCJpbnZhbGlkIGpzb25cIil9dmFyIHN0YXR1c0NvZGU9cG0ucmVzcG9uc2UuY29kZX0iLCJ0eXBlIjoidGV4dCJ9XQ==)

## 3. Service Integration

[![](https://digibp.github.io/images/wiki/2018-04-05_21h34.gif)](https://digibp.github.io/images/wiki/2018-04-05_21h34.gif)

## Echo Endpoint on PutsReq

> This is optional: Just in case the predefined endpoint is not working or may want to create an own instantiation.

You may create an own version of the Echo-Endpoint on [PutsReq](https://www.putsreq.com) using the following script:

```JavaScript
const parsedBody = JSON.parse(request.body);
    
// Build a response
if (parsedBody.variableA && parsedBody.variableB && parsedBody.businessKey) {
    response.status = 200;
    response.headers['Content-Type'] = 'application/json';
    response.body = {
        variableA: parsedBody.variableA + " ECHO!!!",
        variableB: parsedBody.variableB  + " ECHO!!!",
        businessKey: parsedBody.businessKey,
    };
} else {
    response.status = 404;
    response.headers = {};
    response.body = 'not found';
}
```

## References / Links

<sup name="ref1">[1](#ref1r)</sup> _Element Templates_ • [docs.camunda.org/manual/latest/modeler/camunda-modeler/element-templates/](https://docs.camunda.org/manual/latest/modeler/camunda-modeler/element-templates/) and [github.com/camunda/camunda-modeler/tree/master/docs/element-templates](https://github.com/camunda/camunda-modeler/tree/master/docs/element-templates)

