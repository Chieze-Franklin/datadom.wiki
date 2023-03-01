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