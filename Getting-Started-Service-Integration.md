This getting-started illustrates how service integration can be realized with Camunda and the help of Postman without touching Java.

This service integration guide is a follow-up of the [Workflow Getting Started](Getting-Started-Workflow) guide.

> This guide relies on the previous configured settings, as part of the [Workflow Getting Started](Getting-Started-Workflow) guide, such as the Camunda Modeler and a running instantiation of the [`digibp-camunda-template`](https://github.com/DigiBP/digibp-camunda-template) locally (on-premise) or remotely (cloud).

#### Contents:
- [Pre-requisite: Camunda Modeler Templates and Postman](#pre-requisite--camunda-modeler-templates-and-postman)
    - [Camunda Modeler Templates](#camunda-modeler-templates)
    - [Postman](#postman)
- [1. Modelling the Workflow](#1-modelling-the-workflow)
- [2. Integration Engineering and Testing](#2-integration-engineering-and-testing)
    - [Echo-Endpoint](#echo-endpoint)
    - [Step 1: Sample Call](#step-1--sample-call)
    - [Step 2: Import Camunda Environment](#step-2--import-camunda-environment)
    - [Step 3: Pre-request Script](#step-3--pre-request-script)
    - [Step 4: Tests](#step-4--tests)
- [3. Service Integration](#3-service-integration)
    - [Step 1: HTTP Connector and Template](#step-1--http-connector-and-template)
    - [Step 2: Input Parameter](#step-2--input-parameter)
    - [Step 3: Output Parameters](#step-3--output-parameters)
    - [Step 4: Deployment](#step-4--deployment)
- [Echo Endpoint on PutsReq](#echo-endpoint-on-putsreq)
- [References / Links](#references---links)

## Pre-requisite: Camunda Modeler Templates and Postman

You may need to install and configure two artefacts, which are the Camunda Modeler Templates and Postman, for running this tutorial.

### Camunda Modeler Templates

<sup name="ref1r">[1](#ref1)</sup>Element templates allow you create pre-defined configurations for BPMN elements such as service and user tasks. Once applied via the properties panel they provide configured custom inputs to the user.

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
<bpmn:serviceTask camunda:expression="${true}" name="Receive echo" id="Task_001"></bpmn:serviceTask>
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

In engineering, especially in software development, software testing is a fundamental principle. Developers are writing tests before they start with their actual implementation to specify what the application has to fulfil - this is referred to unit testing<sup name="ref2r">[2](#ref2)</sup>.

It is therefore not surprising that testing is not excluded as well when using APIs<sup name="ref3r">[3](#ref3)</sup> and integrating services. Consequently, it is recommended to write API tests prior doing a service integration into a BPMN or CMMN workflow too.

In this guide we are going to integrate the following endpoint:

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

• *Optional:* `businessKey`
  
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

[![Import in Postman](https://img.shields.io/badge/Import%20in-Postman-F47023.svg?longCache=true)](https://app.getpostman.com/run-collection/ad99af123c12958c0d95)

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

### Step 1: Sample Call

As a first step try to send the sample call in Postman by either writing it yourself or importing the call into Postman.

> When importing collections by using the ![DigiBP Postman](https://img.shields.io/badge/DigiBP-Postman-F47023.svg?longCache=true) buttons, you may have to close Postman first and then try to import in Postman again.

### Step 2: Import Camunda Environment

As mentioned above testing is an essential part of engineering. And when testing, you are trying the replicate the reality within a testing environment. Therefore DigiBP provides you with a Postman environment reproducing the Camunda engine and the Camunda HTTP connector extension. You can import that Postman environment by clicking on the following button:

[![DigiBP Camunda Postman Environment](https://img.shields.io/badge/DigiBP%20Camunda-Postman%20Environment-F47023.svg?longCache=true)](https://app.getpostman.com/run-collection/7986893c2e6fcbede810#?env%5BCamunda%5D=W3siZW5hYmxlZCI6dHJ1ZSwia2V5IjoiY2FtdW5kYSIsInZhbHVlIjoidmFyIGV4ZWN1dGlvbj1uZXcgY2xhc3N7Y29uc3RydWN0b3IoKXt0aGlzLmRhdGE9bmV3IE1hcH1nZXRQcm9jZXNzSW5zdGFuY2VJZCgpe3JldHVybiBudWxsPT10aGlzLnByb2Nlc3NJbnN0YW5jZUlkJiYodGhpcy5wcm9jZXNzSW5zdGFuY2VJZD1NYXRoLmZsb29yKDY1NTM2KigxK01hdGgucmFuZG9tKCkpKSksdGhpcy5wcm9jZXNzSW5zdGFuY2VJZH1zZXRQcm9jZXNzSW5zdGFuY2VJZChiKXtudWxsPT10aGlzLnByb2Nlc3NJbnN0YW5jZUlkP3RoaXMucHJvY2Vzc0luc3RhbmNlSWQ9Yjpjb25zb2xlLmVycm9yKFwiSW5pdCBwcm9jZXNzIGluc3RhbmNlIGlkIG9ubHkgb25jZVwiKX1nZXRCdXNpbmVzc0tleSgpe3JldHVybiBudWxsPT10aGlzLnByb2Nlc3NCdXNpbmVzc0tleSYmKHRoaXMucHJvY2Vzc0J1c2luZXNzS2V5PU1hdGguZmxvb3IoNjU1MzYqKDErTWF0aC5yYW5kb20oKSkpKSx0aGlzLnByb2Nlc3NCdXNpbmVzc0tleX1zZXRCdXNpbmVzc0tleShiKXtudWxsPT10aGlzLnByb2Nlc3NCdXNpbmVzc0tleT90aGlzLnByb2Nlc3NCdXNpbmVzc0tleT1iOmNvbnNvbGUuZXJyb3IoXCJJbml0IHByb2Nlc3MgYnVzaW5lc3Mga2V5IG9ubHkgb25jZVwiKX19LHBheWxvYWQ9bmV3IGNsYXNze3NldChiKXt0aGlzLmJvZHk9YixwbS52YXJpYWJsZXMuc2V0KFwicGF5bG9hZFwiLGIpfX07aWYocG0ucmVzcG9uc2Upe3RyeXt2YXIgcmVzcG9uc2U9SlNPTi5zdHJpbmdpZnkocG0ucmVzcG9uc2UuanNvbigpKX1jYXRjaChhKXt2YXIgcmVzcG9uc2U9SlNPTi5zdHJpbmdpZnkoXCJpbnZhbGlkIGpzb25cIil9dmFyIHN0YXR1c0NvZGU9cG0ucmVzcG9uc2UuY29kZX0iLCJ0eXBlIjoidGV4dCJ9XQ==)

> This feature enables you to write test with an environment which makes you feel as you would write directly within Camunda. 

> And yes for the techies, `eval` is evil, but it is currently the only way to integrate predefined JavaScript code into Postman.

For the following two steps ([Pre-request Script](#step-3:-pre-request-script) and [Tests](#step-4:-tests)) you can import a collection as a blueprint:

[![Import in Postman](https://img.shields.io/badge/Import%20in-Postman-F47023.svg?longCache=true)](https://app.getpostman.com/run-collection/fc981c033de9b22ce8db)

### Step 3: Pre-request Script

In the pre-request script tab, you are going to write the script for the Camunda input parameters. In Postman the resulting data of the script is going to be placed into the body of the request. 

Switch to the body tab and set the following postman variable (if you imported the blueprint collection above, it is already there: `{{payload}}`.

Now it is time that you write your pre-request script by using this template:
```JavaScript
// Connector-START • Camunda HTTP Connector JavaScript emulation:
eval(pm.environment.get("camunda"));
// Connector-END

// Test-Data-START • Initialise process variables, and (optionally) business key and/or process id:

    // execution.setBusinessKey("case-001");

// Test-Data-END

// Service-Task-Input-START • Camunda HTTP Connector Input Parameter payload Script:
out = JSON.stringify({
    // Your JSON
});
// Service-Task-Input-END

// Body-START • Postman Body {{payload}}:
payload.set(out);
// Body-END 
```

First emulating the Camunda environment including the process variables and workflow data by defining them between `// Test-Data-START` and `// Test-Data-END` (you may have a glimpse into the solution below).

> Keep in mind to **name your process variables** the same way as defined in tor process model.

Then you are going to write they actual part, which will be embedded into the BPMN model. You are going to produce the payload containing the workflow data serialised as a JSON object by defining it between `// Service-Task-Input-START` and `// Service-Task-Input-END` (you may have a glimpse into the following solution).

```JavaScript
// Connector-START • Camunda HTTP Connector JavaScript emulation:
eval(pm.environment.get("camunda"));
// Connector-END

// Test-Data-START • Initialise process variables, and (optionally) business key and/or process id:
processVariableA = "Data A";
processVariableB = "Data B";
execution.setBusinessKey("case-001");
// Test-Data-END

// Service-Task-Input-START • Camunda HTTP Connector Input Parameter payload Script:
out = JSON.stringify({
    "variableA": processVariableA,
    "variableB": processVariableB,
    "businessKey": execution.getBusinessKey()
});
// Service-Task-Input-END

// Body-START • Postman Body {{payload}}:
payload.set(out);
// Body-END 
```

### Step 4: Tests

In the tests tab of Postman, we are going to write our test script proving the expected results, which then can be used for defining for the Camunda output parameters. Use this template to define your rest scripts:

```JavaScript
// Connector-START • Camunda HTTP Connector JavaScript emulation:
eval(pm.environment.get("camunda"));
// Connector-END

// Service-Task-Output-START • Camunda HTTP Connector Output Parameter Script:
    // object = JSON.parse(response);
// Service-Task-Output-END

// Test-START • Postman Test:
    /* pm.test("Test processVariableA: " + processVariable, function() {
        pm.expect(processVariable).to.include("TEXT");
    }); */
// Test-END
```

For every output parameter in Camunda, which can be considered synonymous with process variable and form field, we will have to specify how to get the result out of the response JSON.

The `response` variable contains the body of the response, which can be depending on the endpoint, serialised as JSON. Between `// Service-Task-Output-START` and `// Service-Task-Output-START`  you are going to define how the system then retrieves the resulting data (you may have a glimpse into the solution below).

> You may have to repeat that procedure for every variable you may want to use. And keep in mind that this is highly depending on the response format of your consuming endpoint.

Finally, the test cycle closes here, by writing the Postman test between `// Test-START` and `// Test-END`. Here you can check if you truly get the expected results.

> Please note that this only works for APIs where you can control the answers.

If you did everything as instructed and shown in the following solution, you should receive a `200 OK` and some passing test.

```JavaScript
// Connector-START • Camunda HTTP Connector JavaScript emulation:
eval(pm.environment.get("camunda"));
// Connector-END

// Service-Task-Output-START • Camunda HTTP Connector Output Parameter processVariableA Script:
object = JSON.parse(response);
processVariableA = object.variableA;
// Service-Task-Output-END

// Service-Task-Output-START • Camunda HTTP Connector Output Parameter processVariableB Script:
object = JSON.parse(response);
processVariableB = object.variableB;
// Service-Task-Output-END

// Test-START • Postman Test:
pm.test("Test processVariableA: " + processVariableA, function() {
    pm.expect(processVariableA).to.include("ECHO");
});
pm.test("Test processVariableB: " + processVariableB, function() {
    pm.expect(processVariableB).to.include("ECHO");
});
// Test-END
```

## 3. Service Integration

Finally, integrate your services into your process model as described in the subsequent steps and shown in the following animation:

[![](https://digibp.github.io/images/wiki/2018-04-05_21h34.gif)](https://digibp.github.io/images/wiki/2018-04-05_21h34.gif)

### Step 1: HTTP Connector and Template

Define (or change) the service task implementation by using the `2. Service Task REST with Body` template. 

This template pre-defines to `Camunda HTTP Connector`<sup name="ref4r">[4](#ref4)</sup>, which can be inspected by switching to the `Connector` tab.

> However the `Camunda HTTP Connector`<sup name="ref4r">[4](#ref4)</sup> can also be configured manually without using a template.

### Step 2: Input Parameter

Copy the Postman pre-request script part between `// Service-Task-Input-START` and `// Service-Task-Input-END` and paste it to the `Script` field of the `Camunda HTTP Connector` input parameter `payload`.

### Step 3: Output Parameters

Copy the Postman tests script part(s) between `// Service-Task-Output-START` and `// Service-Task-Output-START` and paste it to the `Script` field of the `Camunda HTTP Connector` of an output parameter with the name of the corresponding output process variable such as `processVariableA`.

> You may have to repeat this procedure if you would like to initialise further output process variables as shown in the animation above.

### Step 4: Deployment

Now you are ready to deploy your process and test if it works as expected.

## Echo Endpoint on PutsReq

> This is optional: Just in case the predefined endpoint is not working or may want to create an own instantiation.

You may create an own version of the Echo-Endpoint on [PutsReq](https://www.putsreq.com) using the following script:

```JavaScript
const parsedBody = JSON.parse(request.body);
    
// Build a response
if (parsedBody.variableA && parsedBody.variableB) {
    response.status = 200;
    response.headers['Content-Type'] = 'application/json';
    response.body = {
        variableA: parsedBody.variableA + " ECHO!!!",
        variableB: parsedBody.variableB  + " ECHO!!!",
        businessKey: parsedBody.businessKey // optional
    };
} else {
    response.status = 404;
    response.headers = {};
    response.body = 'not found';
}
```

## References / Links

<sup name="ref1">[1](#ref1r)</sup> _Element Templates_ 
- https://docs.camunda.org/manual/latest/modeler/camunda-modeler/element-templates 
- https://github.com/camunda/camunda-modeler/tree/master/docs/element-templates

<sup name="ref2">[2](#ref2r)</sup> _Unit testing_
- https://en.wikipedia.org/wiki/Unit_testing

<sup name="ref3">[3](#ref3r)</sup> _API Debugging and Testing_ 
- https://www.getpostman.com/tools#debug
- https://blog.getpostman.com/2014/03/07/writing-automated-tests-for-apis-using-postman

<sup name="ref4">[4](#ref4r)</sup> _Camunda HTTP Connector_ 
- https://docs.camunda.org/manual/latest/reference/connect/http-connector
- DigiBP Example: https://github.com/DigiBP/digibp-camunda-examples/tree/master/service-task
- Camunda Example: https://github.com/camunda/camunda-bpm-examples/tree/master/servicetask/rest-service
