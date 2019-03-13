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
  - [Step 4: Deployment](#step-4-deployment)
- [Get Pizza Menu Endpoint on PutsReq](#get-pizza-menu-endpoint-on-putsreq)
- [2. Add Pizza Service](#2-add-pizza-service)
  - [Create Add Pizza Model](#create-add-pizza-model)
  - [POST using Postman](#post-using-postman)
  - [Add Pizza-Endpoint](#add-pizza-endpoint)
  - [Test the POST call](#test-the-post-call)
- [Service Integration for POST](#service-integration-for-post)
  - [Step 1: HTTP Connector](#step-1-http-connector-1)
  - [Step 2: Input Parameter](#step-2-input-parameter-1)
  - [Step 3: Output Parameters](#step-3-output-parameters-1)
  - [Step 4: Deployment](#step-4-deployment-1)
- [Add Pizza Endpoint on PutsReq](#add-pizza-endpoint-on-putsreq)
- [References / Links](#references--links)

## Pre-requisite - Postman

Please [install Postman](Installations) before running this tutorial.

It is strongly recommended, to engineer and test a REST API service integration prior integrating it into an executable process or case model. Therefore, this guide is going to illustrate how the engineering and testing can be done using the API development environment Postman.

## 1. Get Pizza Menu Service
In this usecase we model a simple process that will display the menu of a Pizzeria.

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

After clicking on "Send" you should receive the response with all the available Pizza from the Menu (see bottom part of the below image).

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GET-Postman02.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GET-Postman02.PNG)



### Service Integration for GET

Finally, integrate your service into your process model as described in the subsequent steps below:

### Step 1: HTTP Connector

[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu.PNG)

### Step 2: Input Parameter

Sevice Task: Get menu. Input parameter: GET method.
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-Method.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-Method.PNG)

Sevice Task: Get menu. Input parameter: endpoint URL (see bottom-right corner).
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-URL.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-URL.PNG)


### Step 3: Output Parameters

Sevice Task: Get menu. Output parameter: pizzaList. This output paramenter needs to be transformed into a Json object, which is done by the script (see the bottom-right corner).
[![](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-PizzaList.PNG)](https://digibp.github.io/images/wiki/hands-on-service-integration/GetMenu-Connector-PizzaList.PNG)


### Step 4: Deployment

Now you are ready to deploy your process and test if it works as expected.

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
In this usecase a new pizza can be added to the menu of the Pizzeria. 

### Create Add Pizza Model

### POST using Postman

In this guide we are going to integrate the following endpoint:

### Add Pizza-Endpoint
**URL**: [`https://putsreq.com/hpPGiAaf1zr8WOKydhnU`](https://putsreq.com/hpPGiAaf1zr8WOKydhnU)

**Method:** `POST`

**Sample Request**  • *Header:* `Content-Type: application/json` • *Body:*

```JSON
{
    "name": "Napoletana"
}
```
  
**Success Response**  • *Code:* `200 OK` • *Sample Body:*

```JSON
{
    "PizzaMenu": "Margherita, Prosciutto e Funghi, Capricciosa, Boscaiola, Quattro Stagioni, Quattro Formaggi, Bufala, Napoletana"
}
```

**Error Response** • *Code:* `404 UNAUTHORIZED`


### Test the POST call 

## Service Integration for POST

Integrate your services into your process model as described in the subsequent steps as shown below:

[![](https://digibp.github.io/images/wiki/2018-04-05_21h34.gif)](https://digibp.github.io/images/wiki/2018-04-05_21h34.gif)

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

