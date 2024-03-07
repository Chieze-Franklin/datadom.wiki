A service is a wrapper around a repository.

Whenever you register a repository in the domain by calling `domain.registerRepository`,
a service of the same name is created under the hood. This service exposes the same methods exposed by the repository.
However, a service ensures that the relevant rules, events, and middleware are run before and
after certain repository actions.

```ts
import { Domain } from '@datadom/core';
import { CharacterRepository } from './characters';

const domain = new Domain();

domain.createService('character');
domain.registerRepository('character', new CharacterRepository());
```

It is, however, possible to create a service without a concrete repository by calling `domain.createService`.
This way, you can attach all the domain rules, hooks, and event listeners to the service without worrying
about the actual repository that will be associated with the service.

```ts
import { Domain } from '@datadom/core';

const domain = new Domain();

domain.createService('character');
```

Services created this way are associated with a default repository of type `NullRepository`.

To associated a repository to a service created this way, simply call `domain.registerRepository`.
The `NullRepository` repository will be replaced with the provided repository, and all the service's
previously-added rules, hooks, and event listeners will continue to function as expected. This is
great for ensuring domain code remains decoupled from infrastructure code.

```ts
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

## Rules

A rule is a function that resolves to boolean values and is executed before a repository operation.
A resolved value of `false` means the rule is violated, and the repository operation should not continue.

Rules can be attached to a service using `addRule` (for rules that are to run multiple times) and `addRuleOnce` (for rules that are to run only once).

```ts
import { Domain } from '@datadom/core';

const domain = new Domain();

domain.createService('character');

async function entityMustHaveId(data) {
  return !!(data?.id);
}

domain.$('character').addRule('save', entityMustHaveId);
```

The rule `entityMustHaveId` will be executed whenever a repository wants to _save_ an entity.

## Hooks

Hooks (also called middleware) are functions which are passed control during execution of repository operations. Hooks are executed in the order in which they are added, with each hook having the ability to pass control to the next hook or to return a result without calling the next hook. If a hook throws an error, the entire operation fails with a thrown error of type `RepositoryMethodFailedError`.

Hooks can be attached before the repository action using `pre` or after the repository action using `post`.

### Pre Hooks

Pre hooks are added using the `pre` method (or the `addPreHook` method.) Pre hooks run before the repository method and accept the same arguments the repository method accepts, followed by a `next` argument that represents the next hook in the chain.

```ts
domain.$('character').pre('save',(data, next) => {
  console.log('The data to be saved is:', data);
  // To pass control to the next hook, call "next" with or without passing "data" as an argument
  return next(); // same as: return next(data);
});
```

Pre hooks can alter the incoming arguments before they finally get to the repository method.

```ts
domain.$('character').pre('save',(data, next) => {
  // Modify "data" before passing it to the next hook
  const modifiedData = { ...data, newField: 'This field was added in a hook' };
  return next(modifiedData);
});
```

Pre hooks can return a result without calling the next hook or the repository method.

```ts
domain.$('character').pre('save',(data, next) => {
  // Modify "data" before passing it to the next hook
  const modifiedData = { ...data, newField: 'This field was added in a hook' };
  return modifiedData;
});

const result = await domain.$('character').save({ name: 'Test Character' });
console.log(result); // { name: 'Test Character', newField: 'This field was added in a hook' }
```

### Post Hooks

## Events

Services emit events after the successful completion of repository operations. Event listeners receive the input argument as well as the result of the repository operation.

```ts
domain.$('character').on('save', (input, result) => {
  console.log('The repository "save" method was called with the input:', input);
  console.log('The result of the operation is:', result);
});
```

Services emit `error` events whenever a repository operation fails. Event listeners receive error objects.

```ts
domain.$('character').on('error', (error) => logger.error('An error occurred', error));
```

The error object is an instance of `RepositoryMethodFailedError` and exposes a `method` that tells what repository operation threw the error.

```ts
import { RepositoryMethodFailedError } from '@datadom/core';

domain.$('character').on('error', (error: RepositoryMethodFailedError) => {
  logger.error('The repository method that threw the error is:', error.method);
  logger.error('The error message is:', error.message);
  logger.error('The original error is:', error.error);
});
```

To make a listener run only once, you can add it using `once` instead of `on`.

```ts
domain.$('character').once('error', (error) => logger.error('Logging an error only once', error));
```