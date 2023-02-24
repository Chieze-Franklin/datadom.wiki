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

```ts
import { Domain, Model } from 'bizdom';

class User extends Model {
  name: String;
  email: String;
}

const domain = new Domain();
domain.addModel('User', User); 
```
