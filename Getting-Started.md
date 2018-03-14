This getting-started can be used to create a fresh Camunda-based workflow including variables and form fields. Finally, the application can be executed on the Heroku PaaS platform.

- [Stage 1: Running the Camunda Template](#stage-1-running-the-camunda-template)
    - [Download Camunda Template](#download-camunda-template)
    - [Configuration](#configuration)
    - [First Compilation and Boot](#first-compilation-and-boot)
    - [Camunda Web App](#camunda-web-app)
- [Stage 2: Modelling the Workflow](#stage-2-modelling-the-workflow)
    - [Workflow Modelling](#workflow-modelling)
    - [Re-Compilation and Re-Boot](#re-compilation-and-re-boot)
    - [Camunda Tasklist](#camunda-tasklist)
- [Stage 3 - optional: Users and Groups](#stage-3---optional-users-and-groups)
    - [Enable Authorisation](#enable-authorisation)
    - [Define Users and Groups](#define-users-and-groups)
    - [Define Authorisations](#define-authorisations)
- [Stage 4: Heroku PaaS Deployment](#stage-4-heroku-paas-deployment)
    - [New Heroku App](#new-heroku-app)
    - [GitHub-based Deployment](#github-based-deployment)
    - [Logs and Camunda on Heroku](#logs-and-camunda-on-heroku)

## Stage 1: Running the Camunda Template

> To locally run the Camunda project template using the Maven wrapper, the Java development kit (JDK) must be installed and configured as [described in the prerequisites](Prerequisites).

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

### First Compilation and Boot

Now it is time for a first compilation and run of the Camunda Spring Boot microservice.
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

### Camunda Web App

Once the server has been started, the web-based Camunda web app (tasklist, cockpit, admin) can be requested: [https://localhost:8080/](https://localhost:8080/)

Based on the default configuration in the `application.yaml`, the admin username is `demo`, and the password is as well `demo`.

## Stage 2: Modelling the Workflow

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

### Re-Compilation and Re-Boot

Restart and recompile the Camunda Spring Boot microservice.
- On a Windows-based system use the `mvnw.cmd` file to run the application.
- On a OS X and Linux based system use the `mvnw` file.

### Camunda Tasklist

Once the server has been started, the web-based Camunda web app (tasklist, cockpit, admin) can be requested: [https://localhost:8080/](https://localhost:8080/)

Go to the Camunda tasklist and start the modelled workflow.

## Stage 3 - optional: Users and Groups

In the following we are going to create some users and groups in the Camunda admin, to reflect the group assignments in the previous workflow modelling stage.

### Enable Authorisation

Per default, the authorisation has been disabled in the Camunda template. Since we are going to use users and groups, the authorisation should be enabled:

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

## Stage 4: Heroku PaaS Deployment

In this final step, we are going to the deploy our `digibp-camunda-template` based project to Heroku PaaS using a GitHub repository.

Commit and push your changes to a GitHub repository, which you have admin access.

> Please make sure, if you are working in a team, that only one person is committing and pushing the changes to the repository.

### New Heroku App

If haven't already registered to the Heroku PaaS, you have to do so first. Then you can create a new App as shown here (use a different name):

![](https://digibp.github.io/images/wiki/2018-03-13_15h57_24.png)

Since `digibp-camunda-template` is preconfigured in a way that on Heroku a Postgres database is used, you will have to add the Heroku Postgres add-on:

![](https://digibp.github.io/images/wiki/2018-03-13_15h57_49.png)

### GitHub-based Deployment

Then switch to `deploy`, use the GitHub deployment method, and you may have to authorise Heroku to access your GitHub account:

![](https://digibp.github.io/images/wiki/2018-03-13_15h58_16.png)

Search for your GitHub repository and connect it:

![](https://digibp.github.io/images/wiki/2018-03-13_15h59_26.png)

Finally, you can press the button `Deploy Branch` to trigger the deployment process:

![](https://digibp.github.io/images/wiki/2018-03-13_15h59_37.png)

### Logs and Camunda on Heroku

You may want to have a look at the current Logs, which you can find under `more`:

![](https://digibp.github.io/images/wiki/2018-03-13_16h01_00.png)

After the `state changed from starting to up`, you can open the app by using the button `open app`. You should see the Camunda login view:

![](https://digibp.github.io/images/wiki/2018-03-13_16h01_13.png)