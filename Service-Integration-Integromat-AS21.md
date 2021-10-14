<!-- This hands-on reuses the two usecases that were demonstrated in the [service integration](Service-Integration-AS20) session. Each usecase starts with the creation and test o f the API requests with the help of Postman. -->

<!--> This guide relies on the previously configured settings, such as the Camunda Modeler, a running instantiation of the `digibp-camunda-template` on Heroku, Postman and the knowledge gained in the [Hands-on Service Integration](Service-Integration-AS20) guide. -->

#### Contents:
- [Pre-requisites - Integromat, Google account](#pre-requisites---integromat-and-google-account)
- [1. Get Pizza Menu Service](#1.-Get-Pizza-Menu-Service)
  - [1.1 Create the "Get Pizza Menu Process Model"](#1.1-Create-the-"Get-Pizza-Menu-Process-Model")
    - [Step 1: Get Menu](#Step-1:-Get-Menu)
    - [Step 2: Show Menu](#Step-2:-Show-Menu)
    - [Step 3: Deployment](#Step-3:-Deployment)
  - [1.2 Data Structure/Database "Pizza Menu"](#1.2-Data-Structure/Database-"Pizza-Menu")
  - [1.3 Create an external task worker in Integromat](#1.3-Create-an-external-task-worker-in-Integromat)
    - [Step 1: Sign In and Create New Scenario](#Step-1:-Sign-In-and-Create-New-Scenario)
    - [Step 2: Add HTTP module](#Step-2:-Add-HTTP-module)
    - [Step 3: Configure HTTP Make a request](#Step-3:-Configure-HTTP-Make-a-request)
    - [Step 4: Add Google Sheets Select Rows](#Step-4:-Add-Google-Sheets-Select-Rows)
    - [Step 5: Add Tools Text Aggregator](#Step-5:-Add-Tools-Text-Aggregator)
    - [Step 6: Add Tools Set Variable](#Step-6:-Add-Tools-Set-Variable)
    - [Step 7: Add HTTP Make a request](#Step-7:-Add-HTTP-Make-a-request)
- [2. Add Pizza Menu Service](#2.-Add-Pizza-Menu-Service)



## Pre-requisites - Integromat and Google account

* Please [register to Integromat and create a Google account](Installations-AS21) before running this tutorial.


## 1. Get Pizza Menu Service
In this usecase we model a simple process that will display the menu of Mario's Pizzeria.

## 1.1 Create the "Get Pizza Menu Process Model"
Open the Camunda Modeller and create the process model as follows:

[![](https://digibp.github.io\images\wiki\hands-on-service-integration-integromat\GetPizzaMenuProcessModel.png)](https://digibp.github.io\images\wiki\hands-on-service-integration-integromat\GetPizzaMenuProcessModel.png)


> **_HINT:_** We are modeling an executable process, so our process should have a specific ID. When the process is deployed, we can quickly identify the process on Task List based on this ID. Click on the canvas (outside your modeled process) and change the ID on **Properties Panel** tab **General**.
<br> The property ID is used by the process engine as an identifier for the executable process, and it’s best practice to set it to a human-readable name.


## Step 1: Get Menu
Select "Get Menu" service task and choose implementation "External" from the **General** tab. Set a **topic name**. 
[![](https://digibp.github.io\images\wiki\hands-on-service-integration-integromat\GetPizzaMenuGetMenuExternal.png)](https://digibp.github.io\images\wiki\hands-on-service-integration-integromat\GetPizzaMenuGetMenuExternal.png)

> **_HINT:_** Topic name does not have spaces in it. Topic is needed for the communication between the process engine and the external task worker. As part of the confugiration of the external worker (which we are going to build later in this tutorial) Topic will be used to communicate the process engine which type of work it can perform.
  
## Step 2: Show Menu
Select "Show Menu" user task and click on tab **Fields** located on Properties Panel. Add a new form field by clicking on the plus sign, right from  **Form Fields**. Name the form field `pizzaList`. 
<br>This form field will be populated with the available pizza from the Menu once the process runs.

[![](https://digibp.github.io\images\wiki\hands-on-service-integration-integromat\GetPizzaMenuShowMenuFormFields.png)](https://digibp.github.io\images\wiki\hands-on-service-integration-integromat\GetPizzaMenuShowMenuFormFields.png)

  
## Step 3: Deployment
Now we are ready to deploy the process. For that, we are going to use the FHNW DigiBP classroom instantiation. For now, we are not going to run the process. We still have some work to do 😉.
- Enter deployment name and your Tenant ID.
- Enter the deployment endpoint (copy&paste): `https://digibp.herokuapp.com/engine-rest`
- Go to the DigiBP classroom instantiation welcome and landing page: https://digibp.herokuapp.com

## 1.2 Data Structure/Database "Pizza Menu"
Before starting with the external task worker, we need to create our "database" to store the names of pizzas available in Mario's pizzeria. Please create a new Google sheet **Pizza Menu** and create a very simple data structure with just one column "Name" and add data as shown in the figure below.

> Please note that similar data should be stored in the same column. You can extend the data structure by adding more columns like Price, Toppings etc.

> In your project, you can use a database like MySQL or PostgreSQL to store and retrieve data.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Datastructure.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Datastructure.png)

## 1.3 Create an external task worker in Integromat
We will be creating an external service worker that will poll* all requests sent to a certain topic. For this reason, the external service worker needs to be configured by defining a topic. We will then use the Camunda REST API to retrieve the open external tasks subscribed to this topic. The following picture explains how the interaction between a process model and an external service worker takes place. For more details, you can visit [this page](https://camunda.com/best-practices/invoking-services-from-the-process/#_understanding_and_using_strong_external_tasks_strong). 

\* Pooling means that the worked will ask periodically the process engine if there are any units of work waiting for processing.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/External_Task_Worker.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/External_Task_Worker.png)


## Step 1: Sign In and Create New Scenario
Sign in to [Integromat](https://www.integromat.com/en/login). <br>
Click on Create new Scenario button (see the figure below).

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/IntegromatCreateNewScenario.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/IntegromatCreateNewScenario.png)

You will land on a page with a plus sign in the middle of page and by clicking on it, a collection  of services that can be integrated in your scenario is displayed. 

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/IntegromatCreateNewScenarioPlusSign.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/IntegromatCreateNewScenarioPlusSign.png)


## Step 2: Add HTTP module
The first service we need is HTTP. Search for HTTP, click on the HTTP icon and then click on **Make a request**.

- Search for HTTP:
[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/IntegromatCreateNewScenarioSearchHTTP.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/IntegromatCreateNewScenarioSearchHTTP.png)

- Select Make a request:
[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/IntegromatCreateNewScenarioHTTPMakeARequest.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/IntegromatCreateNewScenarioHTTPMakeARequest.png)


> **_HINT:_** Don't forget to save your scenario! <br> We suggest you to save your scenario. On the left upper corner, you can change the scenario name. On the left bottom corner, you will find **CONTROLS**, press the save icon 💾.

## Step 3: Configure HTTP Make a request
We perform a REST API call in order to check if some units of work (identified by Topic name) is waiting for the worker. 
The worker will fetch the tasks and lock the tasks to prevent that one task is being fetched by multiple workers at the same time. To be able to fetch and lock a task, we need to define the URL. The URL is our class room instance on Heroku extended with the REST API `/external-task/fetchAndLock`<br>
- Enter the URL (copy&paste): `https://digibp.herokuapp.com/engine-rest/external-task/fetchAndLock`
- Select Methode **POST**
- Body type **Raw**
- Content type **JSON (application/json)
- Tick **Parse response**

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/IntegromatCreateNewScenarioHTTPMakeARequestConfig1.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/IntegromatCreateNewScenarioHTTPMakeARequestConfig1.png)



Now we have to define the **Request content**, also the body (Please copy&paste).<br>
This is done based on Camunda REST API documentation for external task. For a detailed definition of the properties used in the body, please have a look [here](https://docs.camunda.org/manual/latest/reference/rest/external-task/fetch/).

```JSON
{
  "workerId":"IntegromatWorker",
  "maxTasks":1,
  "asyncResponseTimeout":29000,
  "topics":[
    {
      "topicName":"getPizza",
      "lockDuration":20000,
      "tenantId":"as21"
    }
  ]
}
```
> **_HINT:_** Don't forget to change the tenantId! User you own tenantId.<br> The propertie **topicName** (in our case getPizza) must be the same as you defined in Camunde modeler for the Get Menu service task. If you used a different name to define the Topic in Camunda modeler, please change it accordingly. 

Now press OK in the lower right corner to save your settings. If you do not press OK (which is generally true for all modules you need to configure in Integromat), all the settings you made will disappear.


[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/IntegromatCreateNewScenarioHTTPMakeARequestConfig2.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/IntegromatCreateNewScenarioHTTPMakeARequestConfig2.png)


## Step 4: Add Google Sheets Select Rows
Click to add a new module (+ symbol):
[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/IntegromatAddNewModule.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/IntegromatAddNewModule.png)

As there are many modules, search for and select **Google Sheets**:
[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/IntegromatAddNewModuleGoogleSheets.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/IntegromatAddNewModuleGoogleSheets.png)


As we want to read the contents of the **Pizza Menu** sheet, choose the action **Search Rows**.
[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/IntegromatCreateNewScenarioGoogleSheetsSearchRow1.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/IntegromatCreateNewScenarioGoogleSheetsSearchRow1.png)

Click on Add and create a new connection "read-pizza-menu" and click Continue. You will be redirected to the google sign-in page asking you to trust Integromat. Click on Allow button.

Back in Integromat, choose the spreadsheet **Pizza Menu** and the sheet Pizza (or however you named your sheet - default is Sheet1 if you did not modified the sheet name). Add Filter to check that the column Name exists. Scroll down and set the Maximum number of returned rows to 50. Press OK.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/IntegromatCreateNewScenarioGoogleSheetsSearchRow2.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/IntegromatCreateNewScenarioGoogleSheetsSearchRow2.png)


## Step 5: Add Tools Text Aggregator
Next, add a new module by searching Tools and selecting the **Text Aggregator**. Click on Show advanced settings and add details as shown in the figure below. This will create a comma-separated list of the pizza names.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Text_Aggregator.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Text_Aggregator.png)


## Step 6: Add Tools Set Variable
Add a new module by searching again for Tools and selecting **Set variable**. In the step before we created a comma separated list of all the pizza names and now we create a variable to store this list. 

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/IntegromatCreateNewScenarioToolsSetVariable.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/IntegromatCreateNewScenarioToolsSetVariable.png) -->



## Step 7: Add HTTP Make a request
Finally, add the last module for the response. Add a new module by searching for HTTP and selecting **Make a request**.
This module are going to send the pizza list back to our running process. Before we configure our last module, we need to run our scenario as this "unfinished" scenario. Don't forget to save your scenario - you will get an error message, press **Save anyway**!

To complete the external task we need to know the ID of this specific external task. If you had a look on the Camunda documentation for [fetch and lock external tasks](https://docs.camunda.org/manual/latest/reference/rest/external-task/fetch/), our first module HTTP Make a request is going to receive this ID. We would like to reuse this ID in order to send the response back. Now, we have to run our process on [Camunda Heroku class instance](https://digibp.herokuapp.com/) and we have to execute our scenario in Integromat (even if its not finished yet).
- Go to [Camunda Heroku class instance](https://digibp.herokuapp.com/)
- Login with your tenant
- Select Tasklist
- Start process by selecting your own process (if you changed the name of the process, you will have no issue to find it 😉).
- Go back to Integromat and start only the first module of your scenario:
    - Click with the right mouse on the first module **Make a request" and select **Run this module only**:
    [![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/IntegromatCreateNewScenarioRunThisModuleOnly.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/IntegromatCreateNewScenarioRunThisModuleOnly.png)
    - Afterwords you will get all the properties, including the **ID**, which we need for the configuration of the last module.


> **_HINT:_** If one of the modules in your Integromat scenario received data - indicated by the number in the upper right corner of the module (see picture above) - you can have a look on the input as well the output of this specific module when you click on this number (in the picture above is 1).

Now is the time to configure our last module. Click on the last Module in your scenario HTTP **Make a request**. As we need to complete the external task, we need to send a request to REST API **/external-task/{id}/complete**. For more information, have a look on [Camunda dokumentation](https://docs.camunda.org/manual/latest/reference/rest/external-task/post-complete/).
- Enter the URL: `https://digibp.herokuapp.com/engine-rest/external-task/{id}/complete`
  - The **{id}** need to be adjusted. Delete **{id}** from the URL and select the ID from the list which apears on the left side. 
- Select Methode **POST**
- Select Body type **Raw**
- Select Content type **JSON (application/json)**
- Tick the box **Parse response**
[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/IntegromatCreateNewScenarioHTTPMakeARequestEND1.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/IntegromatCreateNewScenarioHTTPMakeARequestEND1.png)


Almost done! The last task is to configure the **Request content**.
Copy and paste following content:

```JSON
{
  "workerId":"IntegromatWorker",
  "variables":{
    "pizzaList":{
      "value":"{{4.pizzaMenuList}}"
    }
  }
}
```

As the propertie **{{4.pizzaMenuList}}** need to be connected to the variable we created before, make sure that you change this part of the request content as you did bofore for the ID in the URL. Don't forget to press OK.

> **_HINT:_** When we modeled our process in Camunda, we defined a form field for the user task and gave it a specific ID. In this tutorial we have specified the ID as **pizzaList**. In order to display the answer, in our case the pizza list, in this form field, we have to make sure that exactly this ID is used again in the request content. In this way, the data is sent to the correct variable in the process and can then be displayed. 

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/IntegromatCreateNewScenarioHTTPMakeARequestEND2.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/IntegromatCreateNewScenarioHTTPMakeARequestEND2.png)

Now we are done! Congratulation!

Run your scenario (by clicking on **Run once**) and go back to Camunda Heroku class instance and hopefully, you will see your pizza list.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/GetPizzaMenuCamundaFormFieldWithPizzas.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/GetPizzaMenuCamundaFormFieldWithPizzas.png)

If not, don't worry, go back to the beginning of this tutorial and try it again (start from scratch).


## 2. Add Pizza Menu Service