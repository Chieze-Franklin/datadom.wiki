This package is designed to help you capture your business domains, domain models, domain rules, and domain logic.

## Goals

The primary goal of this project is to create a technology-agnostic way of representing business domains (with their models, rules, and logic) so that projects can be built in a truly [domain-driven](https://en.wikipedia.org/wiki/Domain-driven_design) manner. By doing so:

- We can produce code that's easier to picture because we use explicit models, rules, and logic.
- We can produce clean code with obvious layers of abstraction and reduced dependencies on tools.
- We can produce domain-specific code that can be used anywhere (frontend, backend, mobile, etc.) because there is a very clear distinction between _our domain ideas_ and _the tools used in implementing those ideas_.
- We can easily define domain boundaries, which is useful whether you are working on a monolith or a microservice.
- It becomes easier to deal with models that may have different representations in different data sources. For instance, it becomes easier for a model to be read from (and written to) both a Postgres database and [ContentStack](https://www.contentstack.com/).

## Installation

```bash
npm i @datadom/core
```

## Domain

This represents the problem space your project occupies and provides a solution to.

```ts
import { Domain } from '@datadom/core';

const domain = new Domain();
```

[Read more ➡️](https://github.com/Chieze-Franklin/datadom/wiki/Domain)

## Models

These represent your business entities. Models are created from model definitions, which are representations of their shapes.

```ts
import { ID, Domain, Model, ModelDefinition } from '@datadom/core';

class AchievementDefinition implements ModelDefinition {
  id?: ID;
  issueDate?: Date;
  createdAt?: Date;
  updatedAt?: Date;
  deletedAt?: Date;
}

const achievementModel = new Model<AchievementDefinition>(AchievementDefinition);

const domain = new Domain();
domain.addModel('achievement', achievementModel);
```

[Read more ➡️](https://github.com/Chieze-Franklin/datadom/wiki/Models)

## Attributes

Fields in models can be decorated with custom attributes. This is useful for specifying information that may not be derived from TypeScript's type system.

Attributes are applied on fields using the `@attribute` decorator. The decorated field has to be a [getter function](https://www.typescriptlang.org/docs/handbook/2/classes.html#getters--setters).

```ts
import { attribute, ID, ModelDefinition } from '@datadom/core';

class BiteDefinition implements ModelDefinition {
  @attribute({ primaryKey: true })
  @attribute({ allowNull: false, autoIncrement: true })
  get id(): ID | undefined {
    return;
  }
  type: String = 'survey';
  @attribute({ max: 3000 })
  get title(): String | undefined {
    return;
  }
  optional: Boolean = false;
  published: Boolean = false;
}
```

You can add multiple `@attribute` decorators to a field. They will all be merged together, with the top attributes overriding the bottom attributes.

Attributes applied to a field can be gotten during runtime by calling the auto-generated `attributes` field on the decorated field.

```ts
const biteInstance = new BiteDefinition();
console.log(biteInstance.id as any).attributes) // { allowNull: false, autoIncrement: true, primaryKey: true }
```

You may get and set the values of the decorated field using the auto-generated `get` and `set` methods on the field.

```ts
const biteInstance = new BiteDefinition();
(biteInstance.id as any).set('12345')
console.log(biteInstance.id as any).get()) // '12345'
```

Note that when saving to a data store `biteInstance.id` will be saved as a simple value (in this case it will be saved as `'12345'`).

[Read more ➡️](https://github.com/Chieze-Franklin/datadom/wiki/Attributes)

## Relationships

Relationships between models can also be captured in model definitions.

```ts
import { Domain, Model, ModelDefinition, Relationship, One, Many } from '@datadom/core';

interface IdDefinition implements ModelDefinition {
  id: String;
}

interface UserDefinition implements IdDefinition {
  name: String;
  email: String;
  // 'profile' is like a foreign key to the 'id' field in ProfileDefinition
  // the name of the relationship is 'user_profile'
  // relationships need to have names because 2 models can have multiple relationships between them
  // the names help us know what field on one model is related to a field on the other model
  profile: Relationship<'user_profile', One<ProfileDefinition, 'id'>>;
  // one-to-many relationship
  // no need to specify the field of ActionDefinition to reference
  // because no foreign key is created in UserDefinition pointing to ActionDefinition 
  actions: Relationship<'user_actions', Many<ActionDefinition>>;
  // many-to-many relationship
  teams: Relationship<'users_teams', Many<TeamDefinition, 'id'>>;
}

interface ProfileDefinition implements IdDefinition {
  user: Relationship<'user_profile', One<UserDefinition, 'id'>>;
}

// our actions don't have 'id' fields
// so we can extend directly from ModelDefinition
interface ActionDefinition implements ModelDefinition {
  // the other end of the one-to-many relationship called 'user_actions'
  user: Relationship<'user_actions', One<UserDefinition, 'id'>>;
}

interface TeamDefinition implements IdDefinition {
  name: String;
  users: Relationship<'users_teams', Many<UserDefinition, 'id'>>;
}

const domain = new Domain();
const userModel = new Model<UserDefinition>('User', domain);
const profileModel = new Model<ProfileDefinition>('Profile', domain);
const actionModel = new Model<ActionDefinition>('Action', domain);
const teamModel = new Model<TeamDefinition>('Team', domain);
```


***


```ts
type Relationship<K extends string, T extends One | Many> = { [K]: T }
type One<T, K extends keyof T = keyof T> = { definition: T, fields: K, type: 'one' }
type Many<T, K extends keyof T = keyof T> = { definition: T, fields: K, type: 'many' }

interface OneOrMany<T, K extends keyof T = keyof T> {
  <T, K>(): { definition: T, fields: K, type: 'one' | 'many' }
}

function OneFunc<T, K extends keyof T = keyof T>() {
  return ({
    definition: T,
    fields: K,
    type: 'one',
  });
}
```
