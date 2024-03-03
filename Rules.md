Rules are functions that resolve to boolean values and are executed before certain repository operations.
A resolved value of `false` means the rule is violated, and the repository operation should not continue.

Rules can be attached to a specific service or to the domain object, in which case they are available to every service
in the domain.

```ts
import { Domain } from '@datadom/core';

const domain = new Domain();

async function entityMustHaveId(arg) {
  return !!(arg?.input?.id);
}

domain.addRule('save', entityMustHaveId);
```

The rule `entityMustHaveId` will be executed whenever a repository wants to _save_ an entity.