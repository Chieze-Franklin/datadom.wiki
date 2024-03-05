A service is a wrapper around a repository.

Whenever you register a repository in the domain by calling `domain.registerRepository`,
a service of the same name is created under the hood. This service exposes the same methods exposed by the repository.
However, a service ensures that the relevant rules, events, and middleware are run before and
after certain repository actions.

```ts
import { Domain } from '@datadom/core';
import { CharacterRepository } from './characters';

const domain = new Domain();

domain.registerRepository('character', new CharacterRepository());
```

After registering a repository with a domain, you can access the wrapping service in a number of ways,
depending on how strict your type-checking is.

```ts
// access the character service using any of the following notations:

domain.$('character');
(domain as any).$character;
(domain as any)['$character'];
domain.$character; // without strict type-checking
domain['$character']; // without strict type-checking
```

You can attach various hooks, rules, and event listeners to a service to perform actions before and after
various repository operations. This helps the repository methods to concerned with only their tasks and not
have to worry about preconditions, checks, and side effects.

```ts
domain.$('character').on('saving', () => console.log('This event handler runs before an entity is saved by the repository'));
domain.$('character').addRule('save', (data) => {
  console.log('This rule runs before an entity is saved by the repository');

  // ensure that the entity to be saved has a "name" field
  return !!(data?.name);
});
domain.$('character').pre('save', (data, next) => {
  console.log('This hook/middleware runs before an entity is saved by the repository');

  // call "next" to continue to the next middleware in the chain
  // you can call "next" like this "next(data)" or simply like this "next()"
  return next();
});
domain.$('character').pre('save', (data, next) => {
  console.log('This hook/middleware runs before an entity is saved by the repository');

  // call "next" to continue to the next middleware in the chain
  // you can call "next" like this "next(data)" or simply like this "next()"
  return next(data);
});
domain.$('character').pre('save', (data, next) => {
  console.log('This hook/middleware alters the entity that is to be saved by the repository');

  return next({ ...data, field1: 'This field was added in a middleware' });
});
domain.$('character').on('saved', () => console.log('This event handler runs after an entity is saved by the repository'));
```

## Methods Added by a Service

- `create(data: SaveInput<T>): Promise<T>`: This method is an alias for `save(data: SaveInput<T>): Promise<T>`
- `createInstance(data: SaveInput<T>): Promise<Instance<T>>`: This method returns an [instance](https://github.com/Chieze-Franklin/datadom/wiki/Instance) of the model. Instances contain the same fields as models but also contain additional methods like `delete()` and `update()`

## Events

Services emit events after

Services emit `error` events whenever an operation fails.

```ts
domain.$('character').on('error', (error) => logger.error('An error occurred', error));
```