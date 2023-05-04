This hands-on gives you an introduction into the field of service integration with an iSaaS (Make).

The goal is to digitalize a simple process for inspecting a weather forecast of the next day. The depicted service task should connect to a Make scenario utilizing an App of the Make platform itself to retrieve the next day's weather forecast. A process worker can define a city such as “Basel, CH” and let the scenario retrieving the corresponding forecast.

![](https://digibp.github.io/images/wiki/hands-on-low-code-service-integration/Weather-Example.png)

#### Contents:
- [1. Modelling the process](#1-modelling-the-process)
- [2. Creating Make scenario](#2-creating-make-scenario)
- [3. Completing Make scenario](#3-completing-make-scenario)

## 1. Modelling the process
[Watch the hands-on video 📹](https://digibp.github.io/images/wiki/hands-on-low-code-service-integration/Weather-Example-1.mp4)

The first step is to model the process as depicted in the above image and video.

The task “define a city” requires a form field called `localCity`. The task “inspect weather forecast” needs two read-only fields, which are `localCity` and `weatherLocal`.

Apply to the “check weather” service task the [API Connect template](https://github.com/DigiBP/digibp-camunda-classroom/raw/master/modelling/resources/element-templates/digibp_template.json).

## 2. Creating Make scenario
[Watch the hands-on video 📹](https://digibp.github.io/images/wiki/hands-on-low-code-service-integration/Weather-Example-2.mp4)

Now it is about creating the following Make scenario:

![](https://digibp.github.io/images/wiki/hands-on-low-code-service-integration/Weather-Example-Make.png)

1. First create a Webhook and use the URL to retrieve the data structure.
2. Paste this data structure in the service task configuration's URL field.
3. Deploy and run the process once.

Now as Make has retrieved the data structure.

## 2. Completing Make scenario
[Watch the hands-on video 📹](https://digibp.github.io/images/wiki/hands-on-low-code-service-integration/Weather-Example-3.mp4)

As Make has now retrieved the data structure, it is possible to complete the above depicted Make scenario with two further Make Apps.

1. First, add the Weather App and configure it to return the tomorrow's forecast and map the form field / workflow variable `localCity`.
2. Then ise the JSON App to create a plain JSON object containing a variable called `weatherLocal` and map it with the Weather App's `description`, which will then be automatically be mapped to the form field / workflow variable `weatherLocal`.
3. Finally, add a Webhook response to the scenario and map the JSON object as body.

Now you are ready to schedule and/or run the scenario, as well as, the workflow.