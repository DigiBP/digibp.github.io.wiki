This hands-on gives you a basic introduction into workflow modelling, implementation and execution with the Camunda platform.

#### Contents:
- [2. Human process flow](#2-human-process-flow)
- [3. User tasks](#3-user-tasks)
- [4. Task forms](#4-task-forms)
- [5. Read-only task forms](#5-read-only-task-forms)
- [6. Model a gateway](#6-model-a-gateway)
- [7. Configure a gateway](#7-configure-a-gateway)
- [8. Pools, lanes and message flows](#8-pools-lanes-and-message-flows)
- [9. Roles and groups](#9-roles-and-groups)

## 2. Human process flow
[Watch the hands-on video 📹](https://digibp.github.io/images/wiki/hands-on-workflow-basics/pizza-service%20-%20hands-on-2.mp4)

Model the four elementary tasks of the pizza service including start and end event. Please select labels that correspond to the BPMN modelling convention. Deploy the process to the workflow engine and try to execute it in the tasklist app. 

![](https://digibp.github.io/images/wiki/hands-on-workflow-basics/2-pizza-service.png)

## 3. User tasks
[Watch the hands-on video 📹](https://digibp.github.io/images/wiki/hands-on-workflow-basics/pizza-service%20-%20hands-on-3.mp4)

Change the task to user tasks where suitable. Then re-deploy and try to execute it. Now some tasks should appear in the "All Tasks" filter of the tasklist app. You may also consult the cockpit app.

#### Question:
- Please investigate the tasklist app - what can you see now? You may also consult the cockpit app too.

![](https://digibp.github.io/images/wiki/hands-on-workflow-basics/3-pizza-service.png)

## 4. Task forms
[Watch the hands-on video 📹](https://digibp.github.io/images/wiki/hands-on-workflow-basics/pizza-service%20-%20hands-on-4.mp4)

You may have experienced that there are just empty task forms. Please investigate how to add tasks forms. Then re-deploy and execute it, and add some data into the generated tasks forms.

```xml
<bpmn:extensionElements>
    <camunda:formData>
        <camunda:formField id="pizzaType" label="Pizza" type="string" />
        <camunda:formField id="pizzaTopping" label="Topping" type="string" />
        <camunda:formField id="customerAddress" label="Customer Address" type="string" />
        <camunda:formField id="pizzaPrice" label="Price" type="string" defaultValue="19.90" />
        <camunda:formField id="paymentMethod" label="Payment Method" type="string" defaultValue="cash" />
    </camunda:formData>
</bpmn:extensionElements>
```

#### Question:
- Please investigate the tasklist app - what can you see now?

## 5. Read-only task forms
[Watch the hands-on video 📹](https://digibp.github.io/images/wiki/hands-on-workflow-basics/pizza-service%20-%20hands-on-5.mp4)

Not all roles require to manipulate the data. The chef and partially the courier only need to read the data. Therefore, form fields can be made read-only by adding "readonly" as a constraint name. Then re-deploy and execute it, and add some data again into the generated tasks forms.

```xml
<bpmn:extensionElements>
    <camunda:formData>
        <camunda:formField id="pizzaType" label="Pizza" type="string">
            <camunda:validation>
                <camunda:constraint name="readonly" />
            </camunda:validation>
        </camunda:formField>
        <camunda:formField id="pizzaTopping" label="Topping" type="string">
            <camunda:validation>
                <camunda:constraint name="readonly" />
            </camunda:validation>
        </camunda:formField>
        <camunda:formField id="customerAddress" label="Customer Address" type="string">
            <camunda:validation>
                <camunda:constraint name="readonly" />
            </camunda:validation>
        </camunda:formField>
        <camunda:formField id="pizzaPrice" label="Price" type="string">
            <camunda:validation>
                <camunda:constraint name="readonly" />
            </camunda:validation>
        </camunda:formField>
        <camunda:formField id="paymentMethod" label="Payment Method" type="string">
            <camunda:validation>
                <camunda:constraint name="readonly" />
            </camunda:validation>
        </camunda:formField>
    </camunda:formData>
</bpmn:extensionElements>
```

#### Question:
- Please investigate the tasklist app; claim and complete some tasks - how do the forms look like?

## 6. Model a gateway
[Watch the hands-on video 📹](https://digibp.github.io/images/wiki/hands-on-workflow-basics/pizza-service%20-%20hands-on-6.mp4)

Model a xor gateway with two outgoing sequence flows directing whether we have a solvent customer or not. If the customer is illiquid, the process needs to terminate; otherwise, it will continue. Add a default flow marker to the happy-path and your workflow should be executable; otherwise, you will receive an error during deployment.

![](https://digibp.github.io/images/wiki/hands-on-workflow-basics/6-pizza-service.png)

#### Question:
- Why does the modelling alone cause an error?
- How can a gateway technically be implemented?

## 7. Configure a gateway
[Watch the hands-on video 📹](https://digibp.github.io/images/wiki/hands-on-workflow-basics/pizza-service%20-%20hands-on-7.mp4)

Gateways work with workflow data. Add the workflow data for the xor first:

```xml
<bpmn:extensionElements>
    <camunda:formData>
        <camunda:formField id="solvent" label="Solvent Customer?" type="boolean" defaultValue="true" />
    </camunda:formData>
</bpmn:extensionElements>
```

And then configure the paths using '${solvent}' and '${solvent == false}'.

![](https://digibp.github.io/images/wiki/hands-on-workflow-basics/7-pizza-service.png)

#### Questions:
- Where is the workflow data in our process? 

## 8. Pools, lanes and message flows
[Watch the hands-on video 📹](https://digibp.github.io/images/wiki/hands-on-workflow-basics/pizza-service%20-%20hands-on-8.mp4)

Add a "Pizza Service" pool, following the three lanes: "Chef", "Assistant", "Courier". Place the tasks on the appropriate lanes and add a "Customer" collapsed pool. Finally, add some message flows for readability.

#### Questions:
- What impact do the pools and lanes have on the workflow?
- What technical impact do message flows have?

![](https://digibp.github.io/images/wiki/hands-on-workflow-basics/8-pizza-service.png)

## 9. Roles and groups
[Watch the hands-on video 📹](https://digibp.github.io/images/wiki/hands-on-workflow-basics/pizza-service%20-%20hands-on-9.mp4)

Assign corresponding candidate groups to the tasks and execute the workflow. Login with the users and investigate tasklist behaviour. Finally, try to assign a task to a user directly.

- "Chef" lane | "chef" candidate groups
- "Assistant" lane | "assistant" candidate groups
- "Courier" lane | "courier" candidate groups