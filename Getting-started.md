## Introduction

Welcome to the getting started guide for Dynormo, a powerful npm package that provides a typesafe DynamoDB ORM (Object-Relational Mapping) solution. Dynormo simplifies the process of interacting with DynamoDB by providing a clean and intuitive API, while ensuring type safety and reducing the chance of runtime errors.

In this guide, we'll cover the following topics:

1. Installation: How to install the Dynormo package in your project.
2. Configuration: Setting up Dynormo to connect to your DynamoDB instance.
3. Usage: Creating your first item in DynamoDB using Dynormo.

Let's get started!

## 1. Installation

To start using Dynormo in your project, you need to install it via npm. Open your terminal and run the following command:

```bash
npm install dynormo --save-dev
```

## 2. Configuration

Before you can start using Dynormo, you need to configure a few things.

### 2.1. Config file

Create a configuration file called `dynormo.config.json` at the root of your project. This file will contain some configurations need for you `DynormoClient`. You can read more about the configuration file in the [Configuration](Configuration.md) section.

```json
{
  "entities": ["entities/User.json"]
}
```

### 2.2. Entity definition

Create a file called `User.json` in a folder called `entities` at the root of your project. This file will contain the definition of your `User` entity. You can read more about entity definitions in the [Entities](Entities.md) section.
Link this entity and all other entities to the `entities` array in the `dynormo.config.json` file.

```json
{
  "name": "User",
  "table": "dynormo-users",
  "attributes": {
    "partitionKey": {
      "type": "string",
      "partitionKey": true,
      "generator": "UUID"
    },
    "stringAttr1": {
      "type": "string"
    }
  }
}
```

### 2.3. Generate type definitions

The last thing you need to do is generate the type definitions for your entities. This is done by running the following command in your terminal:

```bash
npx dynormo generate
```

This will generate all the type definitions and code needed to interact with your DynamoDB tables inside your `node_modules` folder. You can read more about the `generate` command in the [CLI](Cli.md) section.

### 2.3. DynormoClient

The last thing you need to do is create a `DynormoClient` instance. This is the main entry point for interacting with Dynormo.
It is recommended to create a single `DynormoClient` instance and reuse it throughout your application. You can read more about the `DynormoClient` in the [DynormoClient](DynormoClient.md) section.

```typescript
import { DynormoClient } from ".dynormo";

const client = new DynormoClient({
  client: new DynamoDBClient({
    region: "eu-central-1",
  }),
});
```

## 3. Usage

Now that you have everything set up, you can start using Dynormo to interact with your DynamoDB tables. Let's create a new user in the `dynormo-users` table.

```typescript
import { DynormoClient } from ".dynormo";

const client = new DynormoClient({
  client: new DynamoDBClient({
    region: "eu-central-1",
  }),
});

const user = await client.user.create({
  stringAttr1: "Hello World!",
});
```
