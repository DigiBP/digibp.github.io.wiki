This hands-on contains two usecases for the service integration that can be realized with Camunda. Each usecase starts with the creation and testing of the API requests with the help of Postman.


#### Contents:
- [Pre-requisite - Postman](#pre-requisite---postman)
- [1. Get Pizza Menu Service](#1-get-pizza-menu-service)
  - [Create and Test the HTTP GET request with Postman](#create-and-test-the-http-get-request-with-postman)
  - [Create the "Get Pizza Menu Process Model"](#create-the-%22get-pizza-menu-process-model%22)
  - [Step 1: HTTP Connector](#step-1-http-connector)
  - [Step 2: Input Parameter](#step-2-input-parameter)
  - [Step 3: Output Parameters](#step-3-output-parameters)
  - [Step 4: Show Menu](#step-4-show-menu)
  - [Step 5: Deployment](#step-5-deployment)
- [2. Add Pizza Service](#2-add-pizza-service)
  - [Create and Test the HTTP POST request with Postman](#create-and-test-the-http-post-request-with-postman)
  - [Create the "Add Pizza Process Model"](#create-the-%22add-pizza-process-model%22)
  - [Step 1: Form Field](#step-1-form-field)
  - [Step 2: HTTP Connector](#step-2-http-connector)
  - [Step 3: Input Parameter](#step-3-input-parameter)
  - [Step 4: Output Parameters](#step-4-output-parameters)
  - [Step 5: Show Pizza Menu](#step-5-show-pizza-menu)
  - [Step 6: Deployment](#step-6-deployment)
- [References / Links](#references--links)

## Pre-requisite - Postman

* Please [install Postman](Installations-AS20#3-installation-for-digibp-lecture-7) before running this tutorial.
* Understanding of REST APIs is required.
* This tutorial uses **classroom instance** of Heroku, please use your respective tenant ids, login and passwords provided to you.

It is strongly recommended, to engineer and test a REST API service integration before integrating it into an executable process or case model. Therefore, this guide illustrates how the engineering and testing can be done using the Postman API development environment.

## 1. Get Pizza Menu Service
In this usecase we model a simple process that will display the menu of Mario's Pizzeria.

First we are going to create and test an HTTP GET request using Postman.

### Create and Test the HTTP GET request with Postman

1. Open **Postman** (see the figure below).

2. Select **Method:** `GET`. Next, copy the **URL** endpoint: `https://hook.integromat.com/bvqpvnixf7ygkdcrgla43jkxandf7umi` and paste it in the *Enter request URL* (next to the GET method). 
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GETPostman01.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GETPostman01.PNG)

3. Click on the **Send** button to test the GET request.

In case of **successful response**, the following message will be returned:

• *Code:* `200 OK` • *Sample Body:*

```JSON
{
    "PizzaMenu": "Margherita, Prosciutto e Funghi, Capricciosa, Boscaiola, Quattro Stagioni, Quattro Formaggi, Bufala"
}
```
All the available Pizza from the Menu will appear in the form of a JSON object at the bottom of Postman (see the following figure).
  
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

Select **Connector tab** and enter `http-connector` (copy and paste) in the Connector Id textbox. Add `method` as input parameter with type Text and Value `GET` (see in the figure below). 
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-Method_4_3_0.png)](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-Method_4_3_0.png)

Add the `url` input parameter (see bottom-right corner of the figure below). The URL should refer to the endpoint you tested in Postman for the GET request: `https://hook.integromat.com/txnj9oojyw3rddlcunwsltem8frjhdqc`. This could be different from the one displayed in the image.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-URL_4_3.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-URL_4_3.PNG)

Please note that all parameters (also called variables) are case-sensitive.

### Step 3: Output Parameters

Add the output parameter `pizzaList` of type Script and Script Format `JavaScript`. This output parameter needs to be transformed into a JSON object, which is done by the script (see bottom-right corner of the figure below).
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-PizzaList_4_3_0.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-PizzaList_4_3_0.PNG)

Copy and paste the following code into the Script area.

```JavaScript
object=JSON.parse(response);
pizzaList=object.PizzaMenu;
```

### Step 4: Show Menu

Select "Show Menu" and add the form field `pizzaList`. This form field will be populated with the available pizza from the Menu once the process runs. 
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/ShowMenu-GetScenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/ShowMenu-GetScenario.PNG)

### Step 5: Deployment

Now we are ready to deploy the process and test if it works as expected. 
For that, we are going to use the FHNW DigiBP classroom instantiation. 

- Enter deployment name and your Tenant ID.
- Enter the deployment endpoint (copy&paste): `https://digibp.herokuapp.com/engine-rest/deployment/create`
- Go to the DigiBP classroom instantiation welcome and landing page: https://digibp.herokuapp.com
- If it works, you can yell!!! Else, go back to [step 1](#step-1-http-connector).


## 2. Add Pizza Service
In this usecase a new pizza can be added to the menu of Mario's Pizzeria. 

First we are going to create and test an HTTP POST request using Postman.

### Create and Test the HTTP POST request with Postman

1. Open **Postman** (see the figure below).

2. Select **Method:** `POST`. Next, copy the **URL** endpoint: `https://hook.integromat.com/ys6lpnwgk0dus9fedfkiycc8ietgksfj` and paste it in the *Enter request URL* (next to the POST method). 

3. Fill in the **Headers** with 
- KEY: `Content-Type` 
- VALUE: `application/json`

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/PostmanPost01.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/PostmanPost01.PNG)

4. Click on the "Body" tab, choose the radio option "raw" and paste the following JSON object in the dedicated section (see the figure below).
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
Notice that pizza **Napoletana** has been added to the list of pizza. You can also try with another pizza name, and you will see that the PizzaMenu now has the the other name but no more Napoletana. This is because our service is not smart enough to remember the previously added pizza name :) We will make it smarter in the next session!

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

The variable `name` will hold the name of the pizza that you would like to add.

### Step 2: HTTP Connector

Select **Add Pizza** task and select **Connector** from the General tab in the panel properties (see right-hand side of the figure below). As done previously, enter `http-connector` in the Connector Id.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-PostScenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-PostScenario.PNG)

### Step 3: Input Parameter

Select **Add Pizza** task and add `method` as input parameter and its value `POST` (see the following figure).

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-Method-POSTscenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-Method-POSTscenario.PNG)

Add `headers` as input parameter of type Map. Add a Key `Content-Type` with Value `application/json` (see the following figure).

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-Headers-POSTScenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-Headers-POSTScenario.PNG)

Add `payload` as input parameter. Choose the type Script and enter Script Format as `JavaScript`. Copy and paste the following code snippet into the Script area (see the figure below).

```JavaScript
out = JSON.stringify({
	"name":name
});
```

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-payload-POSTScenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-payload-POSTScenario.PNG)

Add `url` as input parameter (see the following figure). The url should be the POST url that you tested using Postman.

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-url-POSTscenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-url-POSTscenario.PNG)

### Step 4: Output Parameters

Add the output parameter `pizzaList`. This output paramenter needs to be transformed into a JSON object, which is done by the script (see bottom-right corner of the figure below).
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-PizzaList-POSTscenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/AddPizza-PizzaList-POSTscenario.PNG)

Copy and paste the following code into the Script area.
```JavaScript
object=JSON.parse(response);
pizzaList=object.PizzaMenu;
```

### Step 5: Show Pizza Menu

Select "Show Pizza Menu" and add the form field `pizzaList`. This form field will be populated with the available pizza from the Menu once the process runs. 
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/ShowPizzaMenu-POSTscenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/ShowPizzaMenu-POSTscenario.PNG)

### Step 6: Deployment

Now we are ready to deploy the process and test if it works as expected. 
For that, we are going to use the FHNW DigiBP classroom instantiation. 

- Enter deployment name and your Tenant ID.
- Enter the deployment endpoint (copy&paste): `https://digibp.herokuapp.com/engine-rest/deployment/create`
- Go to the DigiBP classroom instantiation welcome and landing page: https://digibp.herokuapp.com
- If it works, you can yell and dance!!! 
  Else, go back to [step 1](#step-1-form-field).


## References / Links

<sup name="ref2">[1](#ref2r)</sup> _API Debugging and Testing_ 
- https://www.getpostman.com/tools#debug
- https://blog.getpostman.com/2014/03/07/writing-automated-tests-for-apis-using-postman

