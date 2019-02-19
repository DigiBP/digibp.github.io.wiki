This in-class hands-on gives you a basic introduction into workflow modelling, implementation and execution with the Camunda platform.

#### Contents:
- [1. Investigate the pizza service and web apps](#1-investigate-the-pizza-service-and-web-apps)
- [2. Model the limited operational human process flow](#2-model-the-limited-operational-human-process-flow)
- [3. User tasks](#3-user-tasks)
- [4. Task forms](#4-task-forms)
- [5. Read-only task forms](#5-read-only-task-forms)
- [6. Model a gateway](#6-model-a-gateway)
- [7. Configure a gateway](#7-configure-a-gateway)
- [8. Pools, lanes and message flows](#8-pools-lanes-and-message-flows)
- [9. Roles and groups](#9-roles-and-groups)
- [10. Data store and data flow](#10-data-store-and-data-flow)
- [11. Message start event](#11-message-start-event)
- [12. Start event forms](#12-start-event-forms)
- [13. Service and rule tasks](#13-service-and-rule-tasks)

## 1. Investigate the pizza service and web apps
Pre-requisite: Form a group of three with your colleagues whose seats are next to you. Assign the following roles: chef, courier and assistant. Create 4+ pizza orders and the roles (users) should do their work.

> How can the roles be selected and differentiated?

> Which roles have access to the cockpit?

> Investigate the instances including tokens, workflow data and identify the variables of them?

> Which roles have access to the admin dashboard?

> Do we have users who are assigned to multiple groups?

![](https://digibp.github.io/images/wiki/hands-on-workflow-basics/1-pizza-service.png)

## 2. Model the limited operational human process flow
Model in the four elementary tasks of the pizza service including start and end event. Please select labels that correspond to the BPMN modelling convention. Deploy the process to the workflow engine and try to execute it in the tasklist app. 

> Why did no task appear in the tasklist? You may also consult the cockpit app.

![](https://digibp.github.io/images/wiki/hands-on-workflow-basics/2-pizza-service.png)

## 3. User tasks
Change the task to user tasks where suitable. Then re-deploy and try to execute it. Now some tasks should appear in the "All Tasks" filter of the tasklist app. You may also consult the cockpit app.

![](https://digibp.github.io/images/wiki/hands-on-workflow-basics/3-pizza-service.png)

## 4. Task forms
You may have experienced that there are just empty task forms. Please investigate how to add tasks forms. Then re-deploy and execute it, and add some data into the generated tasks forms.

## 5. Read-only task forms
Not all roles require to manipulate the data. The chef and partially the courier only need to read the data. Therefore, form fields can be made read-only by adding "readonly" as a constraint name. Then re-deploy and execute it, and add some data again into the generated tasks forms.

## 6. Model a gateway
Model a xor gateway with two outgoing sequence flows directing whether we have a solvent customer or not. If the customer is illiquid, the process needs to terminate; otherwise, it will continue. Add a default flow marker to the happy-path and your workflow should be executable; otherwise, you will receive an error during deployment.

![](https://digibp.github.io/images/wiki/hands-on-workflow-basics/6-pizza-service.png)

## 7. Configure a gateway
Gateways work with workflow data. 

> Where is the workflow data in our process? 

> How can we add deciding workflow data for this gateway? 

> How can the gateway be implemented? 

Add the workflow data for the xor and configure the paths.

![](https://digibp.github.io/images/wiki/hands-on-workflow-basics/7-pizza-service.png)

## 8. Pools, lanes and message flows
Add a "Pizza Service" pool, following the three lanes: "Chef", "Assistant", "Courier". Place the tasks on the appropriate lanes and add a "Customer" collapsed pool. Finally, add some message flows for readability.

> What impact do the pools and lanes have to the workflow?

> What technical impact do message flows have?

![](https://digibp.github.io/images/wiki/hands-on-workflow-basics/8-pizza-service.png)

## 9. Roles and groups
Assign corresponding candidate groups to the tasks and execute the workflow. Login with the users and investigate tasklist behaviour. Finally, try to assign a task to a user directly.

## 10. Data store and data flow
Add a data store and data flow associations to the model for readability.

> What technical impact have the data store and data flow to the workflow?

![](https://digibp.github.io/images/wiki/hands-on-workflow-basics/10-pizza-service.png)

## 11. Message start event
Since we are going to digitalise processes, you may want to receive an email as a starting point. Therefore, you may change the start event to a message start event. If you try to deploy it, you will receive an error, because no message name or reference has been generated. Please create a new message name.

![](https://digibp.github.io/images/wiki/hands-on-workflow-basics/11-pizza-service.png)

## 12. Start event forms
Investigate how you can add a form to the start event. The start event forms are particularly useful for demonstration purposes.

## 13. Service and rule tasks
Finally, you may want to add a "Create order" service task and a "Score customer" rule task for demonstration purposes. Then you will have to configure a fake implementation by adding a `${true}` expression to both tasks. Otherwise, you will receive an error during deployment.

![](https://digibp.github.io/images/wiki/hands-on-workflow-basics/13-pizza-service.png)