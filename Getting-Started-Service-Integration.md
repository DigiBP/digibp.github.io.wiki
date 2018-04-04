This getting-started illustrates how service integration can be realized with Camunda and the help of Postman without touching Java.

#### Contents:
- [1. Camunda Modeler Element Templates](#1-camunda-modeler-element-templates)
    - [Configuring Templates](#configuring-templates)
- [References / Links](#references-links)

## 1. Camunda Modeler Element Templates

Element templates allow you create pre-defined configurations for BPMN elements such as service and user tasks <sup name="ref1r">[1](#ref1)</sup>. Once applied via the properties panel they provide configured custom inputs to the user.

### Configuring Templates

The `digibp-camunda-template` [repository on GitHub](https://github.com/DigiBP/digibp-camunda-template) contains pre-defined Camunda Modeler element templates for the REST-based service integration. You may copy the [`.camunda/element-templates` folder](https://github.com/DigiBP/digibp-camunda-template/tree/master/modelling/.camunda/element-templates) and its [`DigiBP-Templates.json` files/content](https://github.com/DigiBP/digibp-camunda-template/blob/master/modelling/.camunda/element-templates/DigiBP-Templates.json) by considering the following configuration options:

#### Recommended Option
For local template discovery, create a `.camunda/element-templates` folder relative in the directory or any parent directory of the diagrams you are editing.

#### Alternative Option
For global template discovery, you may have to create the resources and element-templates folders:
- On Windows use the `%APPDATA%/camunda-modeler/resources/element-templates` folder.
- On Mac, add a JSON file to the folder `~/Library/Application Support/camunda-modeler/resources/element-templates`

## References / Links

<sup name="ref1">[1](#ref1r)</sup> _Element Templates_ • [docs.camunda.org/manual/latest/modeler/camunda-modeler/element-templates/](https://docs.camunda.org/manual/latest/modeler/camunda-modeler/element-templates/) and [github.com/camunda/camunda-modeler/tree/master/docs/element-templates](https://github.com/camunda/camunda-modeler/tree/master/docs/element-templates)