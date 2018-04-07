This is our FAQ (Frequently Asked Questions) page concerning the Camunda BPM stack and related topics.

#### Contents:
- [Expression](#expression)
    - [What is an expression?](#what-is-an-expression)
- [Other](#other)
    - [How to generate a business key?](#how-to-generate-a-business-key)
    - [XYZ?](#xyz)

## Expression

### What is an expression?

> An expression in Camunda is based on the Unified Expression Language (EL) <sup name="ref1r">[1](#ref1)</sup>

Process variables (sometimes form fields) of the current scope are available inside an expression such as conditional expression of a sequence flow following an (X)OR gateway.

<sup name="ref1">[1](#ref1r)</sup> _Expression Language_ • [docs.camunda.org/manual/latest/user-guide/process-engine/expression-language](https://docs.camunda.org/manual/latest/user-guide/process-engine/expression-language)

## Other

### How to generate a business key?

> Keep in mind that business keys must be defined prior the instantiation of a process.

In an Camunda environment where dependency injection and/or spring beans are available such as in Camunda Spring Boot, `${strongUuidGenerator.getNextId()}` can be used to generate a unique business key by placing this expression into the default value of a form field:

```XML
<camunda:formField defaultValue="${strongUuidGenerator.getNextId()}" id="businessKey" label="Business Key" type="string" />
```

### XYZ?