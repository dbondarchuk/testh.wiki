# Module: models/runners/testStepRunnerRegistry

## Table of contents

### Type Aliases

- [Constructor](../wiki/models.runners.testStepRunnerRegistry#constructor)
- [TestStepRunnerImplementationType](../wiki/models.runners.testStepRunnerRegistry#teststeprunnerimplementationtype)

### Functions

- [Register](../wiki/models.runners.testStepRunnerRegistry#register)
- [getImplementations](../wiki/models.runners.testStepRunnerRegistry#getimplementations)

## Type Aliases

### Constructor

Ƭ **Constructor**<`T`\>: (...`args`: `any`[]) => `T`

#### Type parameters

| Name |
| :------ |
| `T` |

#### Type declaration

• (...`args`)

##### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

#### Defined in

[src/models/runners/testStepRunnerRegistry.ts:3](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testStepRunnerRegistry.ts#L3)

___

### TestStepRunnerImplementationType

Ƭ **TestStepRunnerImplementationType**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `ctor` | [`Constructor`](../wiki/models.runners.testStepRunnerRegistry#constructor)<[`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`ITestStepRunnerProperties`](../wiki/models.runners.iTestStepRunner#iteststeprunnerproperties)\>\> |
| `propertiesType` | [`Constructor`](../wiki/models.runners.testStepRunnerRegistry#constructor)<[`ITestStepRunnerProperties`](../wiki/models.runners.iTestStepRunner#iteststeprunnerproperties)\> |

#### Defined in

[src/models/runners/testStepRunnerRegistry.ts:7](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testStepRunnerRegistry.ts#L7)

## Functions

### Register

▸ **Register**<`T`, `Props`\>(`propertiesType`, ...`aliases`): (`ctor`: `T`) => `any`

Registers test step runner with a specified names

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Constructor`](../wiki/models.runners.testStepRunnerRegistry#constructor)<[`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<`Props`\>\> |
| `Props` | extends [`ITestStepRunnerProperties`](../wiki/models.runners.iTestStepRunner#iteststeprunnerproperties) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `propertiesType` | [`Constructor`](../wiki/models.runners.testStepRunnerRegistry#constructor)<`Props`\> | - |
| `...aliases` | `string`[] | Names to register test step runner |

#### Returns

`fn`

▸ (`ctor`): `any`

##### Parameters

| Name | Type |
| :------ | :------ |
| `ctor` | `T` |

##### Returns

`any`

#### Defined in

[src/models/runners/testStepRunnerRegistry.ts:27](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testStepRunnerRegistry.ts#L27)

___

### getImplementations

▸ **getImplementations**(): `Record`<`string`, [`TestStepRunnerImplementationType`](../wiki/models.runners.testStepRunnerRegistry#teststeprunnerimplementationtype)\>

Gets all implementation of ITestStepRunner

#### Returns

`Record`<`string`, [`TestStepRunnerImplementationType`](../wiki/models.runners.testStepRunnerRegistry#teststeprunnerimplementationtype)\>

All implementations of ITestStepRunner

#### Defined in

[src/models/runners/testStepRunnerRegistry.ts:16](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testStepRunnerRegistry.ts#L16)
