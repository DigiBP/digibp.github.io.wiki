<!-- This hands-on reuses the two usecases that were demonstrated in the [service integration](Service-Integration-AS20) session. Each usecase starts with the creation and test o f the API requests with the help of Postman. -->

<!--> This guide relies on the previously configured settings, such as the Camunda Modeler, a running instantiation of the `digibp-camunda-template` on Heroku, Postman and the knowledge gained in the [Hands-on Service Integration](Service-Integration-AS20) guide. -->

#### Contents:
- [Pre-requisites - Integromat, Google account](#pre-requisites---integromat-and-google-account)
- [1. Get Pizza Menu Service](#1-get-pizza-menu-service)
  - [a. Data Structure/Database](#a-data-structure/database)
  - [b. Create Get Pizza Service API in Integromat](#b-create-get-pizza-service-api-in-integromat)
    - [Step 1: Sign In and Create New Scenario](#step-1-sign-In-and-Create-New-Scenario)
    - [Step 2: Add Webhook for GET](#Step-2-Add-Webhook-for-GET)
    - [Step 3: Add Google Sheets Select Rows](#Step-3-Add-Google-Sheets-Select-Rows)
    - [Step 4: Add Tools - Text Aggregator and Set Variable](#Step-4-Add-Tools---Text-Aggregator-and-Set-Variable)
    - [Step 5: Add Webhook response](#Step-5-Add-Webhook-response)
  - [c. Test the HTTP GET request with Postman](#c-test-the-HTTP-GET-request-with-postman)
  - [d. Integrate API in the "Get Pizza Menu Process Model"](#d-integrate-API-in-the-"get-pizza-menu-process-model")
- [2. Add Pizza Service](#2-add-pizza-service)
  - [a. Create Add Pizza Service API in Integromat](#a-create-add-pizza-service-API-in-integromat)
    - [Step 1: Add Webhook for POST](#Step-1-Add-Webhook-for-POST)
    - [Step 2: Determine data structure of POST](#Step-2-Determine-data-structure-of-POST)
    - [Step 3: Add Google sheets Add Row](#Step-3-Add-Google-sheets-Add-Row)
  - [b. Test the HTTP POST request with Postman](#b-test-the-HTTP-POST-request-with-Postman)
  - [c. Create the "Add Pizza Process Model"](#c-create-the-"Add-Pizza-Process-Model")
  


## Pre-requisites - Integromat and Google account

* Please [register to Integromat and create a Google account](Installations-AS21) before running this tutorial.

## 1. Create an external task worker in Integromat
We will first be creating an external service worker that will poll all requests sent to a certain topic. For this reason, the external service worker needs to be configured by defining a topic. We will then use the Camunda REST API to retrieve the open external tasks subscribed to this topic. The following picture explains how interaction between a process model and an external service workder takes place. For more details, you can visit [this page](https://camunda.com/best-practices/invoking-services-from-the-process/#_understanding_and_using_strong_external_tasks_strong). 

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/External_Task_Worker.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/External_Task_Worker.png)


## 1. Get Pizza Menu Service
We are going to reuse the simple process that displays the menu of Mario's Pizzeria. However, instead of connecting to the putsreq API, we are now going to create our own API.

### a. Data Structure/Database
Before starting with the API, we need to create our "database" to store the names of pizzas available in Mario's pizzeria. Please create a new Google sheet **Pizza Menu** and create a very simple data structure with just one column "Name" and add data as shown in the figure below.

> Please note that similar data should be stored in the same column. You can extend the data structure by adding more columns like Price, Toppings etc.

> In your project, you can use a database like MySQL or PostgreSQL to store and retrieve data.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Datastructure.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Datastructure.png)

### b. Create Get Pizza Service API in Integromat
The next task is to create an API that reads the data from the **Pizza Menu** Google sheet.

#### Step 1: Sign In and Create New Scenario

- Sign in to [Integromat](https://www.integromat.com/en/login).

- Click on Create new Scenario button (see the figure below).

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Create_New_Scenario1.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Create_New_Scenario1.png)

- You will land on a page that displays a collection  of services that can be integrated in your scenario. 

#### Step 2: Add Webhook for GET
- The first service we need is the Webhook. Search for Webhooks (see figure below), click on the Webhooks icon and then click on Continue button.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Create_New_Scenario2.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Create_New_Scenario2.png)

- Click on the blank service icon with a "?" and select Webhooks from the popup that appears.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Create_New_Scenario3.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Create_New_Scenario3.png)

- Choose Custom webhook from the available options.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Create_New_Scenario4.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Create_New_Scenario4.png)

- Next, click on the Add button and add the webhook details as shown in the figure below. Click Save.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Add_Webhook.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Add_Webhook.png)

- You will now see a URL generated by Integromat - this is the endpoint to which we will connect from the Camunda model. Click OK.
    > Please note that every webhook has a unique URL. You should use the one from your webhook by clicking on **Copy address to clipboard** button, and not the one shown in the image below.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Webhook_Endpoint.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Webhook_Endpoint.png)

#### Step 3: Add Google Sheets Select Rows

- Click on Add another module (+ symbol), search for and select Google sheets.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Add_GoogleSheets_Module.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Add_GoogleSheets_Module.png)

- As we want to read the contents of the **Pizza Menu** sheet, choose the action Search Rows.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Select_Search_Rows.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Select_Search_Rows.png)

- Click on Add and create a new connection "read-pizza-menu" and click Continue. You will be redirected to the google sign-in page asking you to trust Integromat. Click on Allow button.

- Back in Integromat, choose the spreadsheet **Pizza Menu** and the sheet Sheet1. Add Filter to check that the column Name exists. Scroll down and set the Maximum number of returned rows to 50.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Connect_To_GoogleSheet.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Connect_To_GoogleSheet.png)


#### Step 4: Add Tools - Text Aggregator

- Next, add a new module by searching Tools and selecting the Text Aggregator. Click on Show advanced settings and add details as shown in the figure below. This will create a comma-separated list of the pizza names.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Text_Aggregator.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Text_Aggregator.png)


#### Step 5: Add Webhook response

- Finally, add the last module for the response. Click on Add another module, choose Webhooks and select Webhook response.

- In the Body, write the json response as shown in the figure. Drag the variable text.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Webhook_response1_4_3.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Webhook_response1_4_3.png)

- Click on Show advanced settings checkbox and the Add Item inside Custom Headers. Enter Key as Content-Type and Value as application/json.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Webhook_response2.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Webhook_response2.png)

- Set Scheduling to ON and Run Scenario Immediately and save the scenario.

The next step is to test your scenario using Postman.

### c. Test the HTTP GET request with Postman

- Open **Postman**.

- Select **Method:** `GET`. Next, copy the URL from the Webhook and paste it in the *Enter request URL* (next to the GET method). 

- Click on the **Send** button to test the GET request.

In case of **successful response**, the following message will be returned:

• *Code:* `200 OK` • *Sample Body:*

```JSON
{
    "PizzaMenu": "Margherita,Prosciutto e Funghi,Capricciosa,Boscaiola,Quattro Stagioni,Quattro Formaggi,Bufala"
}
```

In case of **unsuccessful response**, an appropriate error message will be returned by Integromat.


### d. Integrate API in the "Get Pizza Menu Process Model"

Now that the HTTP GET request works, we are ready to implement the service integration using the **Camunda Modeller**. 

#### Step 1: Process Model
You can reuse the process model created in the [Hands-on Service Integration](Service-Integration-AS20). 

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/ProcessModelGet.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/ProcessModelGet.PNG)


#### Step 2: Replace the URL input parameter
The URL should now point to the Webhook endpoint created in Integromat.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-URL.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-URL.PNG)


#### Step 3: Deployment

Deploy the process to the FHNW DigiBP classroom instantiation. 

- Enter deployment name and your Tenant ID.
- Enter the deployment endpoint (copy&paste): `https://digibp.herokuapp.com/engine-rest/deployment/create`
- Go to the DigiBP classroom instantiation welcome and landing page: https://digibp.herokuapp.com


## 2. Add Pizza Service
As in the previous session, we add a new pizza to the menu of Mario's Pizzeria. 

First we are going to create the API using Integromat.

### a. Create Add Pizza Service API in Integromat

#### Step 1: Add Webhook for POST

- Create a new Scenario and add a Webhook by following step 2 of [Get Pizza Service API in Integromat](###b-create-get-pizza-service-api-in-integromat). However, add a new webhook name add-pizza-menu. Save and schedule the scenario to execute immediately.

#### Step 2: Determine data structure of POST
> **This step is important to determine the data structure of the payload and should preferrably be carried out before adding other modules**. 

- Click on Re-determine data structure button. While the webhook is waiting, copy the address to the clipboard and paste it in Postman as described below.

* Open **Postman**.

* Select **Method:** `POST`. Next, paste the webhook url in the *Enter request URL* (next to the POST method). 

* Fill in the **Headers** with 
- KEY: `Content-Type` 
- VALUE: `application/json`

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/PostmanPost01.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/PostmanPost01.PNG)

* Click on the "Body" tab and paste the following Json object in the dedicated section (see the figure below).
```JSON
{
    "name": "Napoletana"
}
```
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/PostmanPost02.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/PostmanPost02.PNG)

* Click on the **Send** button to test the POST call. 

In case of **successful response**, the following message will be returned:

• *Accepted*  

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Postman_POST_response.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Postman_POST_response.png)

In case of **unsuccessful response**, an appropriate error message will be returned by Integromat.

- After a successful call from Postman, the Webhook should determine the data structure successfully (see figure below).

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Successful_Datastructure_POST.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Successful_Datastructure_POST.png)

#### Step 3: Add Google sheets Add Row

- Next add the Google sheets module and connect to **Pizza Menu** sheet as done previously. However, this time select the action Add Row as we would like to add a new pizza name to the menu list.

- Add a new connection add-pizza-menu and connect to Google sheets by allowing access to Integromat. Choose spreadsheet **Pizza Menu** and Sheet1. In the values, choose the variable "name" as determined by the webhook as a result of the successful POST request.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/GoogleSheet_AddRow.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/GoogleSheet_AddRow.png)

- Schedule the scenario to run immediately and save.

### b. Test the HTTP POST request with Postman
Re-run the same request from Postman as before. This time, after successful response the **Pizza Menu** sheet should get updated with the new pizza name.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Pizza_Added.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Pizza_Added.png)


### c. Create the "Add Pizza Process Model"

Now we are ready to integrate the API in the process model.  

Open the Camunda Modeller and create the process model as follows:

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Add_Pizza_Model.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Add_Pizza_Model.png)

#### Step 1: Form Field

Select the **start event** and create a new form field `name`.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Start_Event.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Start_Event.png)

#### Step 2: HTTP Connector

Select **Add Pizza** task and select **Connector** from the General tab in the panel properties.

#### Step 3: Input Parameter

Select **Add Pizza** task and add the method **POST** as input parameter.

Add **headers** as input parameter as Map with key Content-Type and value application/json.

Add **payload** as input parameter as type Script and JavaScript as the Script format. Add the following code in the Script section:

```JavaScript
out = JSON.stringify({
    "name": name
});
```

Add **url** as input parameter with value copied from the Add Pizza Service webhook endpoint.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration-integromat/Add_Pizza_AllInput.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/Add_Pizza_AllInput.png)


#### Step 4: Get Menu and Show Menu

These tasks are exactly similar to those used in the [Get Pizza Menu Process Model](#step-1-process-model).

#### Step 5: Deployment

Deploy the model on the FHNW DigiBP classroom instantiation. 

- Enter deployment name and your Tenant ID.
- Enter the deployment endpoint (copy&paste): `https://digibp.herokuapp.com/engine-rest`
- Go to the DigiBP classroom instantiation welcome and landing page: https://digibp.herokuapp.com

Congratulations! You have successfully created your own webservice and integrated it into your process model!

## References
https://camunda.com/best-practices/invoking-services-from-the-process/#_understanding_and_using_strong_external_tasks_strong
