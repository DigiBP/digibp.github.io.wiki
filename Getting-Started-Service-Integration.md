This getting-started illustrates how service integration can be realized with Camunda and the help of Postman without touching Java.

This service integration guide is a follow-up of the [Workflow Getting Started](Getting-Started-Workflow) guide.

> This guide relies on the previous configured settings such as the Camunda Modeler, the GitHub repository and the running Heroku instantiation.

#### Contents:
- [1. Postman and Modeler Templates](#1-postman-and-modeler-templates)
    - [Postman](#postman)
    - [Camunda Modeler Templates](#camunda-modeler-templates)
- [2. Integration Engineering and Testing](#2-integration-engineering-and-testing)
    - [Echo-Endpoint](#echo-endpoint)
- [3. Service Tasks](#3-service-tasks)
- [4. Service Integration](#4-service-integration)
- [Echo Endpoint on PutsReq](#echo-endpoint-on-putsreq)
- [References / Links](#references-links)

## 1. Postman and Modeler Templates

You may need to install and configure two artefacts, which are Postman and Camunda Modeler Templates, for running this tutorial. As mentioned above, this guide requires a running instantiation of the [`digibp-camunda-template`](https://github.com/DigiBP/digibp-camunda-template).

### Postman

- [ ] Link to Postman installation
- [ ] Import of the Example Collection
- [ ] What is the environment?

### Camunda Modeler Templates

Element templates allow you create pre-defined configurations for BPMN elements such as service and user tasks <sup name="ref1r">[1](#ref1)</sup>. Once applied via the properties panel they provide configured custom inputs to the user.

The `digibp-camunda-template` [repository on GitHub](https://github.com/DigiBP/digibp-camunda-template) contains pre-defined Camunda Modeler element templates for the REST-based service integration. You may copy the [`.camunda/element-templates` folder](https://github.com/DigiBP/digibp-camunda-template/tree/master/modelling/.camunda/element-templates) and its [`DigiBP-Templates.json` files/content](https://github.com/DigiBP/digibp-camunda-template/blob/master/modelling/.camunda/element-templates/DigiBP-Templates.json) by considering the following two options:

#### Option A: Local Template Discovery (recommended)
For local template discovery (recommended option), copy or create a `.camunda/element-templates` folder relative in the directory or any parent directory of the diagrams you are editing.

#### Option B: Global Template Discovery
For global template discovery (alternative option), you may have to create the resources and element-templates folders:
- On Windows use the `%APPDATA%/camunda-modeler/resources/element-templates` folder.
- On Mac, add a JSON file to the folder `~/Library/Application Support/camunda-modeler/resources/element-templates`

## 2. Integration Engineering and Testing

Start:

[![Run Exercise in Postman](https://img.shields.io/badge/Run%20Exercise%20in-Postman-F47023.svg?longCache=true)](https://app.getpostman.com/run-collection/fc981c033de9b22ce8db#?env%5BCamunda%5D=W3siZW5hYmxlZCI6dHJ1ZSwia2V5IjoiY2FtdW5kYSIsInZhbHVlIjoidmFyIGV4ZWN1dGlvbj1uZXcgY2xhc3N7Y29uc3RydWN0b3IoKXt0aGlzLmRhdGE9bmV3IE1hcH1nZXRQcm9jZXNzSW5zdGFuY2VJZCgpe3JldHVybiBudWxsPT10aGlzLnByb2Nlc3NJbnN0YW5jZUlkJiYodGhpcy5wcm9jZXNzSW5zdGFuY2VJZD1NYXRoLmZsb29yKDY1NTM2KigxK01hdGgucmFuZG9tKCkpKSksdGhpcy5wcm9jZXNzSW5zdGFuY2VJZH1zZXRQcm9jZXNzSW5zdGFuY2VJZChiKXtudWxsPT10aGlzLnByb2Nlc3NJbnN0YW5jZUlkP3RoaXMucHJvY2Vzc0luc3RhbmNlSWQ9Yjpjb25zb2xlLmVycm9yKFwiSW5pdCBwcm9jZXNzIGluc3RhbmNlIGlkIG9ubHkgb25jZVwiKX1nZXRQcm9jZXNzQnVzaW5lc3NLZXkoKXtyZXR1cm4gbnVsbD09dGhpcy5wcm9jZXNzQnVzaW5lc3NLZXkmJih0aGlzLnByb2Nlc3NCdXNpbmVzc0tleT1NYXRoLmZsb29yKDY1NTM2KigxK01hdGgucmFuZG9tKCkpKSksdGhpcy5wcm9jZXNzQnVzaW5lc3NLZXl9c2V0UHJvY2Vzc0J1c2luZXNzS2V5KGIpe251bGw9PXRoaXMucHJvY2Vzc0J1c2luZXNzS2V5P3RoaXMucHJvY2Vzc0J1c2luZXNzS2V5PWI6Y29uc29sZS5lcnJvcihcIkluaXQgcHJvY2VzcyBidXNpbmVzcyBrZXkgb25seSBvbmNlXCIpfX0scGF5bG9hZD1uZXcgY2xhc3N7c2V0KGIpe3RoaXMuYm9keT1iLHBtLnZhcmlhYmxlcy5zZXQoXCJwYXlsb2FkXCIsYil9fTtpZihwbS5yZXNwb25zZSl7dHJ5e3ZhciByZXNwb25zZT1KU09OLnN0cmluZ2lmeShwbS5yZXNwb25zZS5qc29uKCkpfWNhdGNoKGEpe3ZhciByZXNwb25zZT1KU09OLnN0cmluZ2lmeShcImludmFsaWQganNvblwiKX12YXIgc3RhdHVzQ29kZT1wbS5yZXNwb25zZS5jb2RlfSIsInR5cGUiOiJ0ZXh0In1d)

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

Final solution:

[![Run Solution in Postman](https://img.shields.io/badge/Run%20Solution%20in-Postman-F47023.svg?longCache=true)](https://app.getpostman.com/run-collection/d817a87add491220b418#?env%5BCamunda%5D=W3siZW5hYmxlZCI6dHJ1ZSwia2V5IjoiY2FtdW5kYSIsInZhbHVlIjoidmFyIGV4ZWN1dGlvbj1uZXcgY2xhc3N7Y29uc3RydWN0b3IoKXt0aGlzLmRhdGE9bmV3IE1hcH1nZXRQcm9jZXNzSW5zdGFuY2VJZCgpe3JldHVybiBudWxsPT10aGlzLnByb2Nlc3NJbnN0YW5jZUlkJiYodGhpcy5wcm9jZXNzSW5zdGFuY2VJZD1NYXRoLmZsb29yKDY1NTM2KigxK01hdGgucmFuZG9tKCkpKSksdGhpcy5wcm9jZXNzSW5zdGFuY2VJZH1zZXRQcm9jZXNzSW5zdGFuY2VJZChiKXtudWxsPT10aGlzLnByb2Nlc3NJbnN0YW5jZUlkP3RoaXMucHJvY2Vzc0luc3RhbmNlSWQ9Yjpjb25zb2xlLmVycm9yKFwiSW5pdCBwcm9jZXNzIGluc3RhbmNlIGlkIG9ubHkgb25jZVwiKX1nZXRQcm9jZXNzQnVzaW5lc3NLZXkoKXtyZXR1cm4gbnVsbD09dGhpcy5wcm9jZXNzQnVzaW5lc3NLZXkmJih0aGlzLnByb2Nlc3NCdXNpbmVzc0tleT1NYXRoLmZsb29yKDY1NTM2KigxK01hdGgucmFuZG9tKCkpKSksdGhpcy5wcm9jZXNzQnVzaW5lc3NLZXl9c2V0UHJvY2Vzc0J1c2luZXNzS2V5KGIpe251bGw9PXRoaXMucHJvY2Vzc0J1c2luZXNzS2V5P3RoaXMucHJvY2Vzc0J1c2luZXNzS2V5PWI6Y29uc29sZS5lcnJvcihcIkluaXQgcHJvY2VzcyBidXNpbmVzcyBrZXkgb25seSBvbmNlXCIpfX0scGF5bG9hZD1uZXcgY2xhc3N7c2V0KGIpe3RoaXMuYm9keT1iLHBtLnZhcmlhYmxlcy5zZXQoXCJwYXlsb2FkXCIsYil9fTtpZihwbS5yZXNwb25zZSl7dHJ5e3ZhciByZXNwb25zZT1KU09OLnN0cmluZ2lmeShwbS5yZXNwb25zZS5qc29uKCkpfWNhdGNoKGEpe3ZhciByZXNwb25zZT1KU09OLnN0cmluZ2lmeShcImludmFsaWQganNvblwiKX12YXIgc3RhdHVzQ29kZT1wbS5yZXNwb25zZS5jb2RlfSIsInR5cGUiOiJ0ZXh0In1d)

## 3. Service Tasks

## 4. Service Integration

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

