This getting-started illustrates how an iSaaS such as Integromat can be used to integrate services and store data.

This iSaaS guide is a follow-up of the [Service Integration](Getting-Started-Service-Integration) guide.

> This guide relies on the previous configured settings, as part of the [Workflow Getting Started](Getting-Started-Workflow) guide, and knowledge gained in the [Service Integration](Getting-Started-Service-Integration) guide.

#### Contents:
- [Scenario](#scenario)
- [1. Modelling the Workflow](#1-modelling-the-workflow)
    - [Pre-request Script](#pre-request-script)
    - [Tests](#tests)

## Scenario

[![](https://digibp.github.io/images/wiki/2018-04-07_16h37.gif
)](https://digibp.github.io/images/wiki/2018-04-07_16h37.gif
)

## 1. Modelling the Workflow



![](https://github.com/DigiBP/digibp-camunda-examples/raw/master/service-task/images/isaas-service-task.png)

[isaas-service-task.bpmn](https://github.com/DigiBP/digibp-camunda-examples/raw/master/service-task/src/main/resources/modelling/isaas-service-task.bpmn)

### Pre-request Script

```JavaScript
// Connector-START • Camunda HTTP Connector JavaScript emulation:
eval(pm.environment.get("camunda"));
// Connector-END

// Test-Data-START • Initialise process variables, and (optionally) business key and/or process id:
firstName = "Andreas";
lastName = "Martin";
execution.setBusinessKey("case-001");
// Test-Data-END

// Service-Task-Input-START • Camunda HTTP Connector Input Parameter payload Script:
out = JSON.stringify({
    "firstName": firstName,
    "lastName": lastName,
    "businessKey": execution.getBusinessKey()
});
// Service-Task-Input-END

// Body-START • Postman Body {{payload}}:
payload.set(out);
// Body-END 
```

### Tests

```JavaScript
// Connector-START • Camunda HTTP Connector JavaScript emulation:
eval(pm.environment.get("camunda"));
// Connector-END

// Service-Task-Output-START • Camunda HTTP Connector Output Parameter firstName Script:
object = JSON.parse(response);
firstName = object.firstName;
// Service-Task-Output-END

// Service-Task-Output-START • Camunda HTTP Connector Output Parameter lastName Script:
object = JSON.parse(response);
lastName = object.lastName;
// Service-Task-Output-END

// Service-Task-Output-START • Camunda HTTP Connector Output Parameter sheetURL Script:
object = JSON.parse(response);
sheetURL = object.sheetURL;
// Service-Task-Output-END

// Test-START • Postman Test:
pm.test("Test firstName: " + firstName, function() {
    pm.expect(firstName).to.include("");
});
pm.test("Test lastName: " + lastName, function() {
    pm.expect(lastName).to.include("");
});
pm.test("Test sheetURL: " + sheetURL, function() {
    pm.expect(sheetURL).to.include("http");
});
// Test-END
```