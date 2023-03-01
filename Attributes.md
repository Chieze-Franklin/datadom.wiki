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

```ts
// this configuration

@attribute({ allowNull: true, autoIncrement: true, primaryKey: true })
@attribute({ allowNull: false, autoIncrement: false, primaryKey: false })
get id(): ID | undefined {
  return;
}

// is equivalent to

@attribute({ allowNull: true, autoIncrement: true, primaryKey: true })
get id(): ID | undefined {
  return;
}
```

Attributes change the _shape_ of the fields they are applied to by adding some auto-generated fields to the decorated fields.

```ts
const biteInstance = new BiteDefinition();
console.log(biteInstance.id))

/**
* The above log will output this:
{
  attributes: { allowNull: false, autoIncrement: true, primaryKey: true },
  decorated: true,
  get: [Function: get],
  set: [Function: set]
}
*/
```

As you can tell from the log output, attributes applied to a field can be gotten during runtime by calling the auto-generated `attributes` field on the decorated field. This is useful, for instance, if you need to transform the decorated fields to a different case before storing them in a data store.

```ts
const biteInstance = new BiteDefinition();
console.log(biteInstance.id as any).attributes) // { allowNull: false, autoIncrement: true, primaryKey: true }
```

You may get and set the values of the decorated field using the auto-generated `get` and `set` methods on the field.

```ts
const biteInstance = new BiteDefinition();
(biteInstance.id as any).set("12345")
console.log(biteInstance.id as any).get()) // "12345"
```

Note that when saving to a data store `biteInstance.id` will be saved as a simple value (in this case it will be saved as `"12345"`).

To keep your domain models as technology-agnostic as possible, try not to use attributes that are overly specific to given technologies.