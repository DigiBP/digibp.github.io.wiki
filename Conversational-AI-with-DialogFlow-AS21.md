This hands-on demonstrates how to create a Conversational AI implementation with Google Dialogflow for a pizza ordering service. 


#### Contents:
- [Pre-requisite - Google account](#pre-requisite---google-account)
- [1. Dialogflow SignIn](#1-dialogflow-signin)
- [2. Create a basic agent](#2-create-a-basic-agent)
  - [a. Create new agent](#a-create-new-agent)
  - [b. Welcome Intent](#b-welcome-intent)
  - [c. Pizza Ordering Intent](#c-pizza-ordering-intent)
  - [d. Add Goodbye Intent](#d-Add-Goodbye-Intent)
  - [e. Test the Basic Agent](#e-test-the-basic-agent)
- [3. Create a conversational agent](#3-create-a-conversational-agent)
  - [a. Create Entities](#a-create-entities)
  - [b. Link entities to training phrases](#b-link-entities-to-training-phrases)
  - [c. Add Actions and Parameters](#c-add-actions-and-parameters)
  - [d. Add conversation prompts](#d-add-conversation-prompts)
  - [e. Use variables in the default response](#e-Use-variables-in-the-default-response)
  - [f. Test the conversational agent](#f-Test-conversational-agent)
- [4. Add Fulfillment](#4-add-fulfillment)
  - [a. Enable webhook](#a-enable-webhook)
  - [b. Add Fulfillment webhook](#b-add-fulfillment-webhook)
  - [c. Define a custom response from the webhook](#c-define-a-custom-response-from-the-webhook)
- [5. Start a process in Camunda Engine](#5-start-a-process-in-camunda-engine)
- [6. Try advanced features](#6-try-advanced-features)


## Pre-requisite - Google account

You need a Google account to follow this tutorial. 


## 1. Dialogflow SignIn
Access Dialogflow on www.dialogflow.com and you will be directed to the Dialogflow documentation on the Google Cloud. Dialogflow offers two types of services, we will use the "Dialogflow ES" or the essentials service. Click on the "Dialogflow ES" link, as shown in the figure below.

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/After_Login.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/After_Login.png)

Next you will be directed to the Dialogflow ES documentation. Click on the "Go To The Dialogflow ES Console" button to start creating your new agent, as shown in the figure below.

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/ES_Console.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/ES_Console.png)

You will be asked to sign in with your Google account. After successful sign-in, Dialogflow may prompt you for necessary permissions as shown in the figure below.

<!--[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/DialogFlow_Permissions.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/DialogFlow_Permissions.png)-->

<img src="https://digibp.github.io/images/wiki/hands-on-dialogflow/DialogFlow_Permissions.png" alt="" width="200"> <br>


Click on Allow button.

## 2. Create a basic agent
Now you can start creating your basic pizza order agent.

### a. Create new agent
Add the name of your agent, for eg. `PizzaService` and click Create, as shown in the figure below. This will create a new agent and you will be taken to the Intents section.

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Create_New_Agent.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Create_New_Agent.png)

Your agent has two default intents - Default Welcome Intent and Default Fallback Intent. 

### b. Welcome Intent
Let's modify the Default Welcome Intent for the pizza order example.

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Default_Welcome_Intent.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Default_Welcome_Intent.png)

Modify the training phrases as shown below.

```
    hi there
    hello
    hi
```

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Welcome_Training_Phrases.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Welcome_Training_Phrases.png)

Change the default response to fit the pizza example, as shown in the figure. Afterwards please don't forget to press `SAVE` button in the upper right corner.

```
    Hi! I am the Pizza Service Assistant. Let me help you to select a pizza. What kind of pizza would you like?
```

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Welcome_Change_Default_Response.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Welcome_Change_Default_Response.png)

### c. Pizza Ordering Intent
Create another intent to actually place an order for the pizza, called `Pizza Ordering`. Therefore click on `Intents` in the toolbar and then on `CREATE INTENT` button (upper right corner). 

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Pizza_Ordering_New_Intent.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Pizza_Ordering_New_Intent.png)

Add these four training phrases for the *Pizza Ordering* intent as shown below. 

```
    I would like to have a pizza prosciutto with tonno, salami, mozzarella and olives
```
```
    medium
```
```
    large please
```
```
    Pizza Margherita
```

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Pizza_Ordering_Training_Phrases.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Pizza_Ordering_Training_Phrases.png)

Add default responses for the intent as shown below. Thereafter, press the `SAVE` button. 

```
   Perfect! You will get the best pizza from our Pizzeria! Thank you for your order.
```
```
   Very good choice! You will get the best pizza, thank you for calling us.
```

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Pizza_Ordering_Default_Responses.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Pizza_Ordering_Default_Responses.png)

### d. Add Goodbye Intent
It is recommended to add a separate Goodbye intent. Create a new intent as before and name it `Goodbye`. Add the following training phrases:

```
    thank you
```
```
    thanks
```
```
    Goodbye
```
```
    Bye
```

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Goodbye_Intent.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Goodbye_Intent.png)

Modify the default response for the intent:

```
    Bye, have a nice day!
```

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Goodbye_Response.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Goodbye_Response.png)

Your basic Pizza Ordering agent is ready.

### e. Test the Basic Agent
The next step after creating, as usual, is to test. Invoke your agent by typing (or saying) "hi" on the right section of Dialogflow.

<!--[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Test_Agent.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Test_Agent.png)-->
<img src="https://digibp.github.io/images/wiki/hands-on-dialogflow/Test_Agent.png" alt="" width="200"> <br>

You can also use this section to test your changes with every step. If the agent does not respond as expected, go back, make changes and test again until you are satisfied!


## 3. Create a conversational agent
To make the agent smarter, we need to add a few more features. We will first create Entities. Entities are the details that the Pizza Ordering detail needs to know to place a pizza order, like type of pizza, toppings, address etc.

### a. Create Entities
Click on Entities in the left pane, below Intents. You can see two types of entities - custom and system. Custome entities are the ones you can define whereas the system entities are provided by Dialogflow. Create the following custom entities - `PizzaType`, `Size` and `Topping`. Enter the following values for the respective entities:

PizzaType
```
    Margherita
```
```
    Napoli
```
```
    Funghi
```
```
    Salami
```
```
    Hawaii
```
[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Entity_PizzaType.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Entity_PizzaType.png)

Size
```
    large
```
```
    medium
```
```
    small
```
You can add additional synonyms for each value of the entity as seen in the below image.
[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Entity_Size.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Entity_Size.png)


Topping
```
    olives
```
```
    ham
```
```
    mushrooms
```
```
    tuna
```
```
    pepperoni
```
[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Entity_Topping.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Entity_Topping.png)

Select the checkbox **Allow automated expansion** for all entities.

### b. Link entities to training phrases
Now it's time to link the entities to the training phrases in the intent. Go back to the Pizza Ordering intent, double click on, for example, **Margherita** and select the entity $PizzaType (you might have to scroll to the very bottom of the list that appears). Identify all entities in the training phrases and link them to the corresponding entity name, as shown in the figure below.

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Link_Entities_To_Training.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Link_Entities_To_Training.png)

### c. Add Actions and Parameters
To enable a conversation flow, you can add Actions and Parameters. All the entities identified in the training phrases will be displayed in this section as shown below. For more information about Actions and Parameters, please visit [Dialogflow documentation page](https://cloud.google.com/dialogflow/docs/intents-actions-parameters).

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Action_Parameters.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Action_Parameters.png)

You can add additional parameters like Name and Address and choose corresponding **System Entities** i.e entity types provided by Dialogflow. Note that the entities you created earlier are the **Custom Entities**. Since it is possible to specify multiple values for the parameter **Topping**, select the checkbox **IS LIST**.

### d. Add conversation prompts
Select the checkbox **REQUIRED** for all parameters, because in our example we will be asking the user for each one. When **REQUIRED** field is checked, the **PROMPTS** field becomes visible.  In the **PROMPTS** column, specify a question for the user for every parameter, as shown below. 

The sense of **PROMPTS** is, if the end-user does not specify exactly which pizza is ordered, which size, which topping, on which name and to which address during the conversation with the chatbot, then the chatbot asks automatically for this information. 

Press `Define prompts...` and enter the below specified prompts:

Prompt for PizzaType:
 ```What type of pizza would you like?```

Prompt for Size: ```Which size of pizza would you like?```

Prompt for Topping: ```What additional toppings would you like on your pizza?```

Prompt for Name: ```May I know your name?```

Prompt for Address: ```To which address should we deliver your pizza?```

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Prompt.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Prompt.png)

Now your agent can carry on a brief conversation with the user. But don't forget to press the `SAVE` button.

### e. Use variables in the default response
You can now use the variables defined above to define a richer response. For example, notice that in the below response we use the variable $PizzaType and $Topping to include the choices made by the user:

```
Perfect! You will get the best pizza $PizzaType with $Topping from our Pizzeria! Thank you for your order.
```

### f. Test conversational agent
Now it's time to test your conversational agent. Invoke it by saying ***"hi"*** in the testing section as before. The agent should ask questions as specified in the prompts. Conclude the conversation by saying ***"bye"***. 

## 4. Add Fulfillment
Occasionally, you might want your agent to perform some action besides carrying out a conversation, for example, reading/saving data. This can be done by adding a Fulfillment.

### a. Enable webhook
The first step is to enable the webhook for the intent through the control at the bottom of the page.

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Enable_Fulfillment.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Enable_Fulfillment.png)

### b. Add Fulfillment webhook
The next step is to add the webhook (url) to the intent. Go to Fulfillment section, enable webhook and enter the url for the fulfillment. Again, don't forget to click the `SAVE` button at the bottom of the page.

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Fulfillment_webhook.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Fulfillment_webhook.png)

In the ongoing example, a webhook url for an Integromat scenario has been used. The scenario saves the pizza order to a Google sheet. You can use the following url: `https://hook.integromat.com/hg8ua2haxapb02t1o8fs9art40sjbt7s` or create your own scenario as shown below and use it as a webhook. 

**Important**: if you create your own scenario, don't forget to start the scenario in the Integromat, then order pizza in Dialoflow (i.e. answer all required questions until you get the final response "Perfect! You will ...") and then parameters will be visible in the Intregromat. 


[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Integromat_Pizza_Order.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Integromat_Pizza_Order.png)

While creating the new scenario, you will also have to create a new Google sheet to store your pizza order with header as shown in the figure below.

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/GoogleSheet_Pizza_Order.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/GoogleSheet_Pizza_Order.png)

The parameters defined in the Actions and Parameters can be accessed in the Webhook as shown in the image below:

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Webhook_Parameters.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Webhook_Parameters.png)

### c. Define a custom response from the webhook

Consider an agent that retrieves the list of available pizzas from a Google sheet and displays it to the user. In such a case, the response can be sent to the agent by adding a Webhook response module to your scenario and using the key "fulfillmentText".

> Please note that the text in the "fulfillmentText" will overwrite the default response of your intent.

In the Pizza Ordering example, we do not receive a response from Integromat, hence Dialogflow will display the default response for the pizza ordering intent. Following image shows an example of how the webhook response can be manipulated in Integromat to define a custom response using the key "fulfillmentText". In the below example, the Dialogflow agent displays the available menu to the user.

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/Webhook_response.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/Webhook_response.png)

Creating Integromat scenarios has been explained in [Hands-on Service Integration using Integromat](Service-Integration-Integromat-AS21).

## 5. Start a process in Camunda Engine

It is now possible to send the information collected by the chatbot to a process. Let's create a simple process model to see how this can be done.

### a. Create a BPMN process
Please create a simple process model where a chef can view the details of the pizza order and then bake the pizza, as shown in the image below: 

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/ViewAndBake.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/ViewAndBake.png)

Change the Process Id to `ViewAndBake`. We start with a simple start event. The View Pizza Order is a User Task. Add the Form Fields to view the details of the pizza to be baked:

- pizzaType: string
- size: string
- toppings: string

The final task "Bake Pizza" is a manual task.

### b. Modify the Integromat scenario
Next we need to change our Integromat scenario to send a trigger to start our process. For this we will use the [Start Process Instance Camunda REST API](https://docs.camunda.org/manual/latest/reference/rest/process-definition/post-start-process-instance/). This is how the scenario will look: 

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/ScenarioToStartProcess.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/ScenarioToStartProcess.png)

Configure the HTTP Make a request module as below: <br>

- Enter the URL (copy&paste) and replace process id and tenant id: `https://digibp.herokuapp.com/engine-rest/process-definition/key/<your process id>/tenant-id/<your tenant id>/start`
- Select Method **POST**
- Add a Header
    - Name: Content-Type (copy&paste)
    - Value: application/json (copy&paste)
- Body type **Raw**
- Content type **JSON (application/json)**
- Tick **Parse response**

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/HTTPStartProcess_1.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/HTTPStartProcess_1.png)

> **_HINT:_** Don't forget to change the process id and the tenant in the URL! 

Now we have to define the **Request content**, also the body (Please copy&paste).<br>

```JSON
 {
      "variables": {
        "pizzaType" : {
          "value" : "{{1.queryResult.parameters.PizzaType}}",
          "type": "String"
        },
        "size" : {
          "value" : "{{1.queryResult.parameters.Size}}",
          "type": "String"
        },
        "toppings" : {
          "value" : "{{1.queryResult.parameters.Topping}}",
          "type": "String"
        }
      }
    }
```

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/HTTPStartProcess_2.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/HTTPStartProcess_2.png)

Save and schedule the scenario. Now you can place an order through the chatbot and you will see that a new task "View Pizza Order" appears in the Task List in the Camunda Engine.

[![](https://digibp.github.io/images/wiki/hands-on-dialogflow/ViewOrderCamunda.png)](https://digibp.github.io/images/wiki/hands-on-dialogflow/ViewOrderCamunda.png)

## 6. Try advanced features
Try out the following features depending upon your use case:
* Add Yes/No Follow-up intents
* Enable multi-language functionality
* Add input/output contexts
* Add multiple intents and enable fulfillment for each
* Trigger intents based on platform-specific or custom events
* Enable Small Talk
* Re-use a prebuilt agent
* Integrate the agent with Web Demo/Slack/Facebook Messenger

Have fun creating your Conversational AI agent!

For detailed information about Dialogflow, please have a look on [Dialogflow ES documentation page](https://cloud.google.com/dialogflow/es/docs).
