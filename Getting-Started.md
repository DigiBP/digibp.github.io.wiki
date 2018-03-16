This getting-started can be used to create a fresh Camunda-based workflow including variables and form fields. Finally, the application can be executed on the Heroku PaaS platform.

- [1. Camunda Template](#1-camunda-template)
  - [Download Camunda Template](#download-camunda-template)
  - [Configuration](#configuration)
  - [Push to GitHub](#push-to-github)
- [2. Heroku PaaS Deployment](#2-heroku-paas-deployment)
  - [New Heroku App](#new-heroku-app)
  - [GitHub-based Deployment](#github-based-deployment)
  - [Logs and Camunda on Heroku](#logs-and-camunda-on-heroku)
- [3. Modelling the Workflow](#3-modelling-the-workflow)
  - [Workflow Modelling](#workflow-modelling)
  - [Model Storage](#model-storage)
- [4. Testing](#4-testing)
  - [Option A: Local](#option-a-local)
  - [Option B: GitHub and Heroku](#option-b-github-and-heroku)
  - [Option C: Camunda Modeler and Heroku](#option-c-camunda-modeler-and-heroku)
- [5. Configuration of Users and Groups](#5-configuration-of-users-and-groups)
  - [Enable Authorisation](#enable-authorisation)
  - [Define Users and Groups](#define-users-and-groups)
  - [Define Authorisations](#define-authorisations)

## 1. Camunda Template

From a starting point, your repository already contains some artefacts such as strategic and human flow modelling files (BPMN), images or a `README.md` file:

![](https://digibp.github.io/images/wiki/2018-03-13_13h44_48.png)

> Take care not to overwrite your existing files with the now following files from the template project.

### Download Camunda Template

To run the Camunda Spring Boot template engine locally (later on Heroku), download the ZIP file from the `digibp-camunda-template` [repository on GitHub](https://github.com/DigiBP/digibp-camunda-template):

![](https://digibp.github.io/images/wiki/2018-03-13_13h20_03.png)

Extract the ZIP file and copy its content to the folder of your new project:

![](https://digibp.github.io/images/wiki/digibp-camunda-template-stucture.png)

### Configuration

You may want to change the Maven project and JAR name according to your project name, by changing the `artefactId` in the `pom.xml`:

```XML
<artifactId>digibp-denali</artifactId>
```

Besides, you may want to change the Heroku `app.json` [manifest file](https://devcenter.heroku.com/articles/app-json-schema) too:

```JSON
{
  "name": "digibp-denali",
  "description": "digibp-denali",
  "repository": "https://github.com/DigiBP/digibp-denali/tree/master",
  "addons": ["heroku-postgresql:hobby-dev"],
  "logo": "https://avatars3.githubusercontent.com/u/25099178?s=200&v=4",
  "keywords": ["FHNW"]
}
```

### Push to GitHub

Copy the files, and commit and push your changes to a GitHub repository, which you have admin access.

> Please make sure, if you are working in a team, that only one person is committing and pushing the changes to the repository.

## 2. Heroku PaaS Deployment

In this step, we are going to the deploy our `digibp-camunda-template` based project to Heroku PaaS using a GitHub repository.

### New Heroku App

If haven't already registered to the Heroku PaaS, you have to do so first. Then you can create a new App as shown here (use a different name):

![](https://digibp.github.io/images/wiki/2018-03-13_15h57_24.png)

Since `digibp-camunda-template` is preconfigured in a way that on Heroku a Postgres database is used, you will have to add the Heroku Postgres add-on:

![](https://digibp.github.io/images/wiki/2018-03-13_15h57_49.png)

### GitHub-based Deployment

Then switch to `deploy`, use the GitHub deployment method, and you may have to authorise Heroku to access your GitHub account (only applies for the first time):

![](https://digibp.github.io/images/wiki/2018-03-13_15h58_16.png)

Search for your GitHub repository and connect it (only applies for the first time):

![](https://digibp.github.io/images/wiki/2018-03-13_15h59_26.png)

Finally, you can press the button `Deploy Branch` to trigger the deployment process:

![](https://digibp.github.io/images/wiki/2018-03-13_15h59_37.png)

### Logs and Camunda on Heroku

You may want to have a look at the current Logs, which you can find under `more`:

![](https://digibp.github.io/images/wiki/2018-03-13_16h01_00.png)

After the `state changed from starting to up`, you can open the app by using the button `open app`. You should see the Camunda login view:

![](https://digibp.github.io/images/wiki/2018-03-13_16h01_13.png)

Based on the default configuration in the `application.yaml`, the admin username is `demo`, and the password is as well `demo`.

## 3. Modelling the Workflow

Try to model the Food Service process using the Camunda modeller.

> If you just copy existing files, make sure that you create new ids for the process and the messages.

### Workflow Modelling

Model the process as follows and check `executable`:

![](https://digibp.github.io/images/wiki/2018-03-13_15h44_28.png)

You may have to generate a new `message`, if you have a message start event:

![](https://digibp.github.io/images/wiki/2018-03-13_15h46_11.png)

Define some form fields (workflow variables) on the start event:

![](https://digibp.github.io/images/wiki/2018-03-13_15h44_46.png)

You may want to assign a user group to a user task:

![](https://digibp.github.io/images/wiki/2018-03-13_15h44_56.png)

Besides, you also want to reuse the fields (workflow variables) here:

![](https://digibp.github.io/images/wiki/2018-03-13_15h45_09.png)

You may want to assign a user group to a user task:

![](https://digibp.github.io/images/wiki/2018-03-13_15h45_20.png)

Besides, you also want to reuse the fields (workflow variables) here - form fields can also be made read-only:

![](https://digibp.github.io/images/wiki/2018-03-13_15h45_27.png)

You may want to assign a user group to a user task:

![](https://digibp.github.io/images/wiki/2018-03-13_15h45_36.png)

Finally, you also want to reuse the fields (workflow variables) here as well - form fields can also be made read-only:

![](https://digibp.github.io/images/wiki/2018-03-13_15h45_42.png)

### Model Storage

Save your model under `src\main\resources\modelling` to get collected by the Camunda workflow engine.

> Please make sure, if you are working in a team, that only one person is committing and pushing a model with the same name and process ID to the repository.

## 4. Testing

There are three options for testing your workflow models using the Camunda engine. You can select just one option or a combination of it.
- [Option A: Local](#option-a-local) is the local testing execution of the Camunda engine, locally on your machine (computer). This option is preferred to iteratively test your process models, HTML forms or JavaScript files, without the requirement of committing un-tested artefacts to your repository.
- [Option B: GitHub and Heroku](#option-b-github-and-heroku) is the remote testing method on the Heroku PaaS using the GitHub repository. This option is preferred test your process models, HTML forms or JavaScript files when it is not possible to start the Camunda engine on a local machine. As a drawback, you may have to commit un-tested artefacts to your repository, and you may have to consult the logs on Heroku.
- [Option C: Camunda Modeler and Heroku](#option-c-camunda-modeler-and-heroku) is the remote testing method on the Heroku PaaS using the Camunda modeller. This option is preferred if you want to test BPMN, DMN and CMMN files only and it is not possible to start the Camunda engine on a local machine. As a drawback, you can prove BPMN, DMN and CMMN models only and you may have to consult the logs on Heroku.

### Option A: Local

> To locally run the Camunda project template using the Maven wrapper, the Java development kit (JDK) must be installed and configured as [described in the prerequisites](Prerequisites).

Compile and run the Camunda Spring Boot microservice:
- On a Windows-based system use the `mvnw.cmd` file to run the application.
- On a OS X and Linux based system use the `mvnw` file.

![](https://digibp.github.io/images/wiki/2018-03-13_13h57_19.png)

Maven now starts collecting the dependencies (which takes a moment for the first time), compiles and packages the application. Finally, the application will be stared:

![](https://digibp.github.io/images/wiki/2018-03-13_13h57_28.png)

> Although the Camunda template has been tested carefully, there are some possibilities for error.

Some common errors are: 
- JDK is not correctly installed - see [prerequisites](Prerequisites).
- Port 8080 is already in use by another application. Then try to change to port in the `application-local.yaml` file.
- Maven could not download all dependencies accurately due to network errors. Then try to delete the `.m2` folder in your `users` folder.

Once the server has been started, the web-based Camunda web app (tasklist, cockpit, admin) can be requested: [http://localhost:8080/](http://localhost:8080/)

Based on the default configuration in the `application.yaml`, the admin username is `demo`, and the password is as well `demo`.

### Option B: GitHub and Heroku

Commit and push your changes to a GitHub repository, which you have admin access.

> Please make sure, if you are working in a team, that only one person is committing and pushing the changes of the same file(s) to the repository.

[Re-deploy your application on Heroku](#github-based-deployment) your application on Heroku (option B and C) to reflect the changes.

After the `state changed from starting to up`, you can open the app by using the button `open app`. You should see the Camunda login view:

![](https://digibp.github.io/images/wiki/2018-03-13_16h01_13.png)

Based on the default configuration in the `application.yaml`, the admin username is `demo`, and the password is as well `demo`.

### Option C: Camunda Modeler and Heroku

> Please note that this feature is [currently available in the ALPHA version of the Camunda modeler only](https://blog.camunda.com/post/2018/03/camunda-modeler-1120-alpha-3-released/#deploy-diagrams-directly-from-the-camunda-modeler). You may download the alpha version: [https://camunda.org/release/camunda-modeler/1.12.0-alpha-3/](https://camunda.org/release/camunda-modeler/1.12.0-alpha-3/)

You can deploy BPMN, DMN and CMMN diagrams directly from the modeler.

First, you must have a configured deployment endpoint - preferably to the Heroku instantiation:

![](https://digibp.github.io/images/wiki/2018-03-16_18h57_09.gif)

Then you can deploy the current diagram by clicking the deploy icon in the menu bar and choose `Deploy Current Diagram`:

![](https://digibp.github.io/images/wiki/2018-03-16_19h10_09.gif)

## 5. Configuration of Users and Groups

In the following we are going to create some users and groups in the Camunda admin, to reflect the group assignments in the previous workflow modelling stage.

### Enable Authorisation

Per default, the authorisation has been disabled in the Camunda template. Since we are going to use users and groups, the authorisation should be enabled in the `application.yaml` file:

```YAML
camunda:
  bpm:
    admin-user:
      id: demo
      password: demo
    filter:
      create: All Tasks
    authorization:
      enabled: true
```

> Depending on the preferred testing and deployment option. You may have to restart and recompile the Camunda Spring Boot microservice (option A) or [re-deploy your application on Heroku](#github-based-deployment) your application on Heroku (option B and C) to enable the authorisation.

### Define Users and Groups

First, we are going to create three groups - assistant, chef and courier:

![](https://digibp.github.io/images/wiki/2018-03-13_15h41_04.png)

Then we create three users and assign them to the groups - Beppe (assistant), Matteo (chef) and Silvio (courier):

![](https://digibp.github.io/images/wiki/2018-03-13_15h41_21.png)

### Define Authorisations

As a next step, we are going to give some rights (authorisations) to the groups and users.

First, we define which group has access to which Camunda application (Resource ID: tasklist):

![](https://digibp.github.io/images/wiki/2018-03-13_15h41_32.png)

Then, we define which filter the groups can see in the tasklist:

![](https://digibp.github.io/images/wiki/2018-03-13_15h41_43.png)

Next, we define who can do what concerning process definitions:

![](https://digibp.github.io/images/wiki/2018-03-13_15h42_05.png)

And finally, the assistant group can start a process (create an instance):

![](https://digibp.github.io/images/wiki/2018-03-13_15h42_11.png)