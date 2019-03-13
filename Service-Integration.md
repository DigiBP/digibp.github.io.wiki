This getting-started illustrates how service integration can be realized with Camunda and the help of Postman.

> This guide relies on the previous configured settings, such as the Camunda Modeler and a running instantiation of the `digibp-camunda-template` on Heroku.

#### Contents:
- [Pre-requisite - Postman](#pre-requisite---postman)
- [1. Get Pizza Menu Service](#1-get-pizza-menu-service)
  - [Create Get Pizza Menu Model](#create-get-pizza-menu-model)
  - [GET using Postman](#get-using-postman)
  - [Get Pizza Menu-Endpoint](#get-pizza-menu-endpoint)
  - [Test the GET call](#test-the-get-call)
  - [Service Integration for GET](#service-integration-for-get)
  - [Step 1: HTTP Connector](#step-1-http-connector)
  - [Step 2: Input Parameter](#step-2-input-parameter)
  - [Step 3: Output Parameters](#step-3-output-parameters)
  - [Step 4: Show Menu](#step-4-show-menu)
  - [Step 5: Deployment](#step-5-deployment)
- [Get Pizza Menu Endpoint on PutsReq](#get-pizza-menu-endpoint-on-putsreq)
- [2. Add Pizza Service](#2-add-pizza-service)
  - [Create Add Pizza Model](#create-add-pizza-model)
  - [POST using Postman](#post-using-postman)
- [Service Integration for POST](#service-integration-for-post)
  - [Step 1: HTTP Connector](#step-1-http-connector-1)
  - [Step 2: Input Parameter](#step-2-input-parameter-1)
  - [Step 3: Output Parameters](#step-3-output-parameters-1)
  - [Step 4: Deployment](#step-4-deployment)
- [Add Pizza Endpoint on PutsReq](#add-pizza-endpoint-on-putsreq)
- [References / Links](#references--links)

## Pre-requisite - Postman

Please [install Postman](Installations) before running this tutorial.

It is strongly recommended, to engineer and test a REST API service integration prior integrating it into an executable process or case model. Therefore, this guide is going to illustrate how the engineering and testing can be done using the API development environment Postman.

## 1. Get Pizza Menu Service
In this usecase we model a simple process that will display the menu of Mario's Pizzeria.

### Create Get Pizza Menu Model

Using Camunda Modeller, create the process as follows:

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/ProcessModelGet.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/ProcessModelGet.PNG)


### GET using Postman

In engineering, especially in software development, software testing is a fundamental principle. Developers are writing tests before they start with their actual implementation to specify what the application has to fulfil - this is referred to unit testing<sup name="ref1r">[1](#ref2)</sup>.

It is therefore not surprising that testing is not excluded as well when using APIs<sup name="ref2r">[2](#ref3)</sup> and integrating services. Consequently, it is recommended to test your API calls before doing a service integration into a BPMN or CMMN workflow too.



In this guide we are going to integrate the following endpoint:

### Get Pizza Menu-Endpoint
**URL**: [`https://putsreq.com/0T83h2p0LDp0dxrKiYHH`](https://putsreq.com/0T83h2p0LDp0dxrKiYHH)

**Method:** `GET`
  
**Success Response**  • *Code:* `200 OK` • *Sample Body:*

```JSON
{
    "PizzaMenu": "Margherita, Prosciutto e Funghi, Capricciosa, Boscaiola, Quattro Stagioni, Quattro Formaggi, Bufala"
}
```

**Error Response** • *Code:* `404 UNAUTHORIZED`

### Test the GET call

As a first step try to send the sample call in Postman by following the images:

Set the method to GET and past the endpoint URL.
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GETPostman01.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GETPostman01.PNG)

Click on "Send". Next, have a look at the response (bottom part of the figure below). All the available Pizza from the Menu should appear in the form of a Json object.
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GET-Postman02.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GET-Postman02.PNG)



### Service Integration for GET

Finally, integrate your service into your process model as described in the subsequent steps below:

### Step 1: HTTP Connector

Select "Get menu" and select "Connector" from the General tab in the panel properties (see left-hand side of the figure below).
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu.PNG)

### Step 2: Input Parameter

Select "Get menu" and add GET method as input parameter (see in the figure below). 
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-Method.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-Method.PNG)

Select "Get menu" and add the URL input parameter (see bottom-right corner of the figure below). The URL refers to the endpoint created in PutsReq: `https://putsreq.com/0T83h2p0LDp0dxrKiYHH`
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-URL.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-URL.PNG)


### Step 3: Output Parameters

Select "Get menu" and add the output parameter "pizzaList". This output paramenter needs to be transformed into a Json object, which is done by the script (see bottom-right corner of the figure below).
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-PizzaList.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-PizzaList.PNG)


### Step 4: Show Menu

Select "Show Menu" and add the form field "pizzaList". This form field will be populated with the available pizza from the Menu once the process runs. 
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/ShowMenu-GetScenario.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/ShowMenu-GetScenario.PNG)

### Step 5: Deployment

Now you are ready to deploy your process and test if it works as expected. For that, you are encouraged to use the FHNW DigiBP classroom instantiation. 

- Enter deployment name and your Tenant ID.
- Enter the deployment endpoint (copy&paste): `https://digibp.herokuapp.com/rest/deployment/create`
- Go to the DigiBP classroom instantiation welcome and landing page: https://digibp.herokuapp.com
- If it works, you can yell!!! Else, go back to [step 1](#step-1-http-connector).

## Get Pizza Menu Endpoint on PutsReq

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

### Create Add Pizza Model

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/ProcessModelPOST.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/ProcessModelPOST.PNG)

### POST using Postman

In this guide we are going to integrate the following endpoint: [`https://putsreq.com/hpPGiAaf1zr8WOKydhnU`](https://putsreq.com/hpPGiAaf1zr8WOKydhnU)

1. Open **Postman** (see the figure below).

2. Select **Method:** `POST`. Next, copy the **URL** endpoint: `https://putsreq.com/hpPGiAaf1zr8WOKydhnU` and paste it in the *Enter request URL* (next to the POST method). 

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

**Congrats!!!** You made it!!! Proceed to [Service Integration for Post](#service-integration-for-post). 

In case of **unsuccessful response**, the following message will be returned:

• *Code:* `404 UNAUTHORIZED`

**Try again. You can make it!!!**

## Service Integration for POST

Integrate your services into your process model as described in the subsequent steps as shown below:



### Step 1: HTTP Connector



### Step 2: Input Parameter



### Step 3: Output Parameters



### Step 4: Deployment

Now you are ready to deploy your process and test if it works as expected.

## Add Pizza Endpoint on PutsReq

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

<sup name="ref1">[1](#ref1r)</sup> _Unit testing_
- https://en.wikipedia.org/wiki/Unit_testing

<sup name="ref2">[2](#ref2r)</sup> _API Debugging and Testing_ 
- https://www.getpostman.com/tools#debug
- https://blog.getpostman.com/2014/03/07/writing-automated-tests-for-apis-using-postman

