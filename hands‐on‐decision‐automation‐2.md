# Pizza Service – Side Dish Decision Automation

This hands-on extends the existing Pizza Service BPMN workflow with a DMN decision that recommends an included side dish based on the pizza type and season. The five videos show how to adapt the BPMN process and forms, create a DRD with two decision tables, and deploy and test the solution in CIB seven.

#### Contents
- [1. BPMN and Forms](#1-bpmn-and-forms)
- [2. DMN DRD](#2-dmn-drd)
- [3. Decision Table Pizza Style](#3-decision-table-pizza-style)
- [4. Decision Table Side Dish](#4-decision-table-side-dish)
- [5. Deployment and Testing](#5-deployment-and-testing)

## 1. BPMN and Forms
[Watch the hands-on video 📹](https://digibp.github.io/images/wiki/hands-on-decision-automation-2/pizza-service-side-dish-1.mp4)

Extend the Pizza Service workflow with a **Business Rule Task** called *Recommend included side dish* on the successful order path, before *Bake pizza*. Configure the DMN decision reference (`side-dish`), binding (`latest`), result variable (`sideDish`), and result mapping (`singleEntry`). Update the order form to collect `pizzaType` and `season`, and show the resulting `sideDish` in the pizza form as a read-only field. **Important:** Use the decision ID `side-dish`, not the definitions ID `pizza-service-side-dish`.

## 2. DMN DRD
[Watch the hands-on video 📹](https://digibp.github.io/images/wiki/hands-on-decision-automation-2/pizza-service-side-dish-2.mp4)

Create a DMN Decision Requirements Diagram (DRD) named *Pizza Service Side Dish*, with the definitions ID `pizza-service-side-dish`. Add two decisions: **Pizza style**, based on the input **Pizza type**, and **Side dish**, based on **Pizza style** and **Season**. Connect the input data and decisions as shown.

![Pizza Service DRD](https://digibp.github.io/images/wiki/hands-on-decision-automation-2/pizza-service-side-dish-2.jpeg)

## 3. Decision Table Pizza Style
[Watch the hands-on video 📹](https://digibp.github.io/images/wiki/hands-on-decision-automation-2/pizza-service-side-dish-3.mp4)

Configure the first decision table to classify the selected pizza as vegetarian or meat-based. Use `pizzaType` as the input expression and `pizzaStyle` as the output name (type `string`). Enter these allowed values:

**Pizza type – input values:**
```text
"Margherita","Funghi","Prosciutto","Diavola"
```

**Pizza style – output values:**
```text
"Vegetarian","Meat"
```

Create four rules: *Margherita* and *Funghi* are vegetarian; *Prosciutto* and *Diavola* contain meat.

![Pizza style decision table](https://digibp.github.io/images/wiki/hands-on-decision-automation-2/pizza-service-side-dish-3.jpeg)

## 4. Decision Table Side Dish
[Watch the hands-on video 📹](https://digibp.github.io/images/wiki/hands-on-decision-automation-2/pizza-service-side-dish-4.mp4)

Configure the final decision table with input expressions `season` and `pizzaStyle`, and output name `sideDish` (type `string`). Set the decision ID to `side-dish`, which must match the BPMN Business Rule Task.

**Season – input values:**
```text
"Spring","Summer","Autumn","Winter"
```

**Pizza style – input values:**
```text
"Vegetarian","Meat"
```

**Side dish – output values:**
```text
"Tomato soup","Green salad","Mushroom salad","Roasted vegetables","Mixed salad"
```

Define the rules as follows (an empty pizza-style input matches both styles):

| Season | Pizza style | Side dish |
|---|---|---|
| `"Spring","Summer"` | *(empty)* | `"Mixed salad"` |
| `"Autumn"` | `"Vegetarian"` | `"Mushroom salad"` |
| `"Autumn"` | `"Meat"` | `"Roasted vegetables"` |
| `"Winter"` | `"Vegetarian"` | `"Tomato soup"` |
| `"Winter"` | `"Meat"` | `"Green salad"` |

![Side dish decision table](https://digibp.github.io/images/wiki/hands-on-decision-automation-2/pizza-service-side-dish-4.jpeg)

## 5. Deployment and Testing
[Watch the hands-on video 📹](https://digibp.github.io/images/wiki/hands-on-decision-automation-2/pizza-service-side-dish-5.mp4)

Deploy the DMN model and the updated BPMN process, then start a new Pizza Service instance. Select a pizza type and season in the order form, complete the task, and check the recommended side dish in *Bake pizza*. For example, **Funghi** in **Autumn** produces **Mushroom salad**. Use **Cockpit** to inspect the executed decisions and their input/output values.