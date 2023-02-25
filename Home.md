Welcome to the bizdom wiki!

This package is designed to help you capture your business domain, domain models and domain rules.

## Installation

```bash
npm i bizdom
```

```ts
import { Domain } from 'bizdom';
```

## Domain

This is the object that represents the implementation of your business domain, with its models and rules.

```ts
import { Domain } from 'bizdom';

const domain = new Domain();
```

## Domain Model

This represents your business domain models.
Models are created with model definitions, which are representations of their shapes.

```ts
import { Domain, Model, ModelDefinition } from 'bizdom';

interface UserDefinition implements ModelDefinition {
  name: String;
  email: String;
}

const domain = new Domain();
const userModel = new Model<UserDefinition>('User', domain);
```

## Relationship

Relationships between models can also be captured in model definitions.

```ts
import { Domain, Model, ModelDefinition, Relationship, HasOne, HasMany } from 'bizdom';

interface IdDefinition implements ModelDefinition {
  id: String;
}

interface UserDefinition implements IdDefinition {
  name: String;
  email: String;
  // 'profile' is like a foreign key to the 'id' field in ProfileDefinition
  // the name of the relationship
  profile: Relationship<'user_profile', HasOne<ProfileDefinition, 'id'>>;
  // one-to-many relationship
  // no need to specify the field of ActionDefinition to reference
  // because no foreign key is created in UserDefinition pointing to ActionDefinition 
  actions: Relationship<'user_actions', HasMany<ActionDefinition>>;
  // many-to-many relationship
  teams: Relationship<'users_teams', HasMany<TeamDefinition, 'id'>>;
}

interface ProfileDefinition implements IdDefinition {
  user: Relationship<'user_profile', HasOne<UserDefinition, 'id'>>;
}

// our actions don't have 'id' fields
// so we can extend directly from ModelDefinition
interface ActionDefinition implements ModelDefinition {
  // the other end of the one-to-many relationship called 'user_actions'
  user: Relationship<'user_actions', HasOne<UserDefinition, 'id'>>;
}

interface TeamDefinition implements IdDefinition {
  name: String;
  users: Relationship<'users_teams', HasMany<UserDefinition, 'id'>>;
}

const domain = new Domain();
const userModel = new Model<UserDefinition>('User', domain);
const profileModel = new Model<ProfileDefinition>('Profile', domain);
```


***


```ts
type Relationship<k extends string, > = Record<k,  
type HasOne<T, K extends keyof T = keyof T>
```
