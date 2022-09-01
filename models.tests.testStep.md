# Module: models/tests/testStep

## Table of contents

### Classes

- [TestSteps](../wiki/models.tests.testStep.TestSteps)

### Interfaces

- [TestStep](../wiki/models.tests.testStep.TestStep)

### Functions

- [getProperties](../wiki/models.tests.testStep#getproperties)
- [stepsWrapper](../wiki/models.tests.testStep#stepswrapper)

## Functions

### getProperties

▸ **getProperties**(`step`, `variables?`): `Promise`<`Record`<`string`, `any`\>\>

Gets step properties and evaluates using variables

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `step` | [`TestStep`](../wiki/models.tests.testStep.TestStep) | Test step |
| `variables?` | [`VariablesContainer`](../wiki/models.variables.variablesContainer.VariablesContainer) | If provided, will try evaluate using variables |

#### Returns

`Promise`<`Record`<`string`, `any`\>\>

Step properties

#### Defined in

[src/models/tests/testStep.ts:172](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/tests/testStep.ts#L172)

___

### stepsWrapper

▸ **stepsWrapper**(`steps`, `variables`): [`TestSteps`](../wiki/models.tests.testStep.TestSteps)

Creates new TestSteps from list steps and additional variables

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `steps` | [`TestStep`](../wiki/models.tests.testStep.TestStep)[] | List of steps |
| `variables` | [`Variables`](../wiki/models.variables.variables#variables) | Additional variables |

#### Returns

[`TestSteps`](../wiki/models.tests.testStep.TestSteps)

Wrapper around test steps and variables

#### Defined in

[src/models/tests/testStep.ts:197](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/tests/testStep.ts#L197)
