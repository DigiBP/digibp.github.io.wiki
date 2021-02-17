This hands-on contains two usecases for the service integration that can be realized with Camunda. Each usecase starts with the creation and test of the API requests with the help of Postman.

> This guide relies on the previous configured settings, such as the Camunda Modeler and a running instantiation of the `digibp-camunda-template` on Heroku.

#### Contents:
- [Pre-requisite - Postman](#pre-requisite---postman)
- [1. Get Pizza Menu Service](#1-get-pizza-menu-service)
  - [Create and Test the HTTP GET request with Postman](#create-and-test-the-http-get-request-with-postman)
  - [Create the "Get Pizza Menu Process Model"](#create-the-get-pizza-menu-process-model)
  - [Step 1: HTTP Connector](#step-1-http-connector)
  - [Step 2: Input Parameter](#step-2-input-parameter)
  - [Step 3: Output Parameters](#step-3-output-parameters)
  - [Step 4: Show Menu](#step-4-show-menu)
  - [Step 5: Deployment](#step-5-deployment)
- [OPTIONAL: Get Pizza Menu Endpoint on PutsReq](#optional-get-pizza-menu-endpoint-on-putsreq)
- [2. Add Pizza Service](#2-add-pizza-service)
  - [Create and Test the HTTP POST request with Postman](#create-and-test-the-http-post-request-with-postman)
  - [Create the "Add Pizza Process Model"](#create-the-add-pizza-process-model)
  - [Step 1: Form Field](#step-1-form-field)
  - [Step 2: HTTP Connector](#step-2-http-connector)
  - [Step 3: Input Parameter](#step-3-input-parameter)
  - [Step 4: Output Parameters](#step-4-output-parameters)
  - [Step 5: Show Pizza Menu](#step-5-show-pizza-menu)
  - [Step 6: Deployment](#step-6-deployment)
- [OPTIONAL: Add Pizza Endpoint on PutsReq](#optional-add-pizza-endpoint-on-putsreq)
- [References / Links](#references--links)

## Pre-requisite - Postman

Please [install Postman](Installations) before running this tutorial.

It is strongly recommended, to engineer and test a REST API service integration prior integrating it into an executable process or case model. Therefore, this guide is going to illustrate how the engineering and testing can be done using the API development environment Postman.

## 1. Get Pizza Menu Service
In this usecase we model a simple process that will display the menu of Mario's Pizzeria.

First we are going to create and test an HTTP GET request using Postman.

### Create and Test the HTTP GET request with Postman

1. Open **Postman** (see the figure below).

2. Select **Method:** `GET`. Next, copy the **URL** endpoint: [`https://putsreq.com/0T83h2p0LDp0dxrKiYHH`](https://putsreq.com/0T83h2p0LDp0dxrKiYHH) and paste it in the *Enter request URL* (next to the POST method). 
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GETPostman01.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GETPostman01.PNG)

3. Click on the **Send** button to test the GET request.

In case of **successful response**, the following message will be returned:

• *Code:* `200 OK` • *Sample Body:*

```JSON
{
    "PizzaMenu": "Margherita, Prosciutto e Funghi, Capricciosa, Boscaiola, Quattro Stagioni, Quattro Formaggi, Bufala"
}
```
All the available Pizza from the Menu will appear in the form of a Json object at the bottom of Postman (see the following figure).
  
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GET-Postman02.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GET-Postman02.PNG)

In case of **unsuccessful response**, the following message will be returned:

• *Code:* `404 UNAUTHORIZED`


### Create the "Get Pizza Menu Process Model"

Now that the HTTP GET request works, we are ready to implement the service integration using the **Camunda Modeller**. 

Open the Camunda Modeller and create the process model as follows:

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/ProcessModelGet.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/ProcessModelGet.PNG)

### Step 1: HTTP Connector

Select "Get menu" and select "Connector" from the **General tab** in the panel properties (see right-hand side of the figure below).
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu.PNG)

### Step 2: Input Parameter

Select **Connector tab** and add GET method as input parameter (see in the figure below). 
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-Method.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-Method.PNG)

Add the URL input parameter (see bottom-right corner of the figure below). The URL refers to the endpoint created in PutsReq: `https://putsreq.com/0T83h2p0LDp0dxrKiYHH`
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-URL.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-URL.PNG)


### Step 3: Output Parameters

Add the output parameter "pizzaList". This output paramenter needs to be transformed into a Json object, which is done by the script (see bottom-right corner of the figure below).
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-PizzaList.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-PizzaList.PNG)


### Step 4: Show Menu

Select "Show Menu" and add the form field "pizzaList". This form field will be populated with the available pizza from the Menu once the process runs. 
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/ShowMenu-GetScenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/ShowMenu-GetScenario.PNG)

### Step 5: Deployment

Now we are ready to deploy the process and test if it works as expected. 
For that, we are going to use the FHNW DigiBP classroom instantiation. 

- Enter deployment name and your Tenant ID.
- Enter the deployment endpoint (copy&paste): `https://digibp.herokuapp.com/engine-rest/deployment/create`
- Go to the DigiBP classroom instantiation welcome and landing page: https://digibp.herokuapp.com
- If it works, you can yell!!! Else, go back to [step 1](#step-1-http-connector).

## OPTIONAL: Get Pizza Menu Endpoint on PutsReq

> This is optional: Just in case the predefined endpoint is not working or may want to create an own instantiation.

You may create an own version of the Get Pizza Menu-Endpoint on [PutsReq](https://www.putsreq.com) using the following script:

```JavaScript
var msgPizza = '';

msgPizza = 'Margherita, Prosciutto e Funghi, Capricciosa, Boscaiola, Quattro Stagioni, Quattro Formaggi, Bufala';

// Build a response
response.body = {
    'PizzaMenu':msgPizza
    };
```

## 2. Add Pizza Service
In this usecase a new pizza can be added to the menu of Mario's Pizzeria. 

First we are going to create and test an HTTP POST request using Postman.

### Create and Test the HTTP POST request with Postman

1. Open **Postman** (see the figure below).

2. Select **Method:** `POST`. Next, copy the **URL** endpoint: [`https://putsreq.com/etxiYnqeITnDenpHHdT1`](https://putsreq.com/etxiYnqeITnDenpHHdT1) and paste it in the *Enter request URL* (next to the POST method). 

3. Fill in the **Headers** with 
- KEY: `Content-Type` 
- VALUE: `application/json`

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/PostmanPost01.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/PostmanPost01.PNG)

4. Click on the "Body" tab and paste the following Json object in the dedicated section (see the figure below).
```JSON
{
    "name": "Napoletana"
}
```
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/PostmanPost02.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/PostmanPost02.PNG)

5. Click on the **Send** button to test the POST call 

In case of **successful response**, the following message will be returned:

• *Code:* `200 OK` • *Sample Body:*

```JSON
{
    "PizzaMenu": "Margherita, Prosciutto e Funghi, Capricciosa, Boscaiola, Quattro Stagioni, Quattro Formaggi, Bufala, Napoletana"
}
```
Notice that pizza `Napoletana` has been added to the list of pizza.

**Congrats!!!** You made it!!! Proceed to [Create Add Pizza Process Model](#create-add-pizza-process-model). 

In case of **unsuccessful response**, the following message will be returned:

• *Code:* `404 UNAUTHORIZED`

**Try again. You can make it!!!**


### Create the "Add Pizza Process Model"

Now that the HTTP POST request works, we are ready to implement the service integration using the **Camunda Modeller**. 

Open the Camunda Modeller and create the process model as follows:

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/ProcessModelPOST.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/ProcessModelPOST.PNG)

### Step 1: Form Field

Select the **start event** and create a new form field `name` (see the following figure).

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/StartEvent-POSTScenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/StartEvent-POSTScenario.PNG)

### Step 2: HTTP Connector

Select **Add Pizza** task and select **Connector** from the General tab in the panel properties (see right-hand side of the figure below).

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-PostScenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-PostScenario.PNG)

### Step 3: Input Parameter

Select **Add Pizza** task and add the method **POST** as input parameter (see the following figure).

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-Method-POSTscenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-Method-POSTscenario.PNG)

Add **headers** as input parameter (see the following figure).

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-Headers-POSTScenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-Headers-POSTScenario.PNG)

Add **payload** as input parameter (see the following figure).

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-payload-POSTScenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-payload-POSTScenario.PNG)

Add **url** as input parameter (see the following figure).

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-url-POSTscenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-url-POSTscenario.PNG)

### Step 4: Output Parameters

Add the output parameter "pizzaList". This output paramenter needs to be transformed into a Json object, which is done by the script (see bottom-right corner of the figure below).
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-PizzaList-POSTscenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-PizzaList-POSTscenario.PNG)

### Step 5: Show Pizza Menu

Select "Show Pizza Menu" and add the form field "pizzaList". This form field will be populated with the available pizza from the Menu once the process runs. 
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/ShowPizzaMenu-POSTscenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/ShowPizzaMenu-POSTscenario.PNG)

### Step 6: Deployment

Now we are ready to deploy the process and test if it works as expected. 
For that, we are going to use the FHNW DigiBP classroom instantiation. 

- Enter deployment name and your Tenant ID.
- Enter the deployment endpoint (copy&paste): `https://digibp.herokuapp.com/engine-rest/deployment/create`
- Go to the DigiBP classroom instantiation welcome and landing page: https://digibp.herokuapp.com
- If it works, you can yell and dance!!! 
  Else, go back to [step 1](#step-1-form-field).

## OPTIONAL: Add Pizza Endpoint on PutsReq

> This is optional: Just in case the predefined endpoint is not working or may want to create an own instantiation.

You may create an own version of the Add Pizza-Endpoint on [PutsReq](https://www.putsreq.com) using the following script:

```JavaScript
const parsedBody = JSON.parse(request.body);
var msgPizza = "Margherita, Prosciutto e Funghi, Capricciosa, Boscaiola, Quattro Stagioni, Quattro Formaggi, Bufala";

// Build a response
if (parsedBody.name) {
    response.status = 200;
    
    response.headers['Content-Type'] = 'application/json';
    response.body = {
        "PizzaMenu": msgPizza + ", " + parsedBody.name
    };
    
} else {
    response.status = 404;
    response.headers = {};
    response.body = 'not found';
}
```

## References / Links

<sup name="ref2">[1](#ref2r)</sup> _API Debugging and Testing_ 
- https://www.getpostman.com/tools#debug
- https://blog.getpostman.com/2014/03/07/writing-automated-tests-for-apis-using-postman

