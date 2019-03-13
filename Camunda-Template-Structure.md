## Camunda Template

From a starting point, your repository already contains some artefacts such as strategic and human flow modelling files (BPMN), images or a `README.md` file:

![](https://digibp.github.io/images/wiki/2018-03-13_13h44_48.png)

> Take care not to overwrite your existing files with the now following files from the template project.

Your GitHub group repository already contains the Camunda Template. 

### Camunda Template Structure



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