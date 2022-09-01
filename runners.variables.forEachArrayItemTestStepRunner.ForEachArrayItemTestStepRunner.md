# Class: ForEachArrayItemTestStepRunner

[runners/variables/forEachArrayItemTestStepRunner](../wiki/runners.variables.forEachArrayItemTestStepRunner).ForEachArrayItemTestStepRunner

Runs specified test step for each of the elements of the selector.
Each element will be stored in variable ELEMENT

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`ForEachArrayItemTestStepRunnerProperties`](../wiki/runners.variables.forEachArrayItemTestStepRunner.ForEachArrayItemTestStepRunnerProperties)\>

  ↳ **`ForEachArrayItemTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.variables.forEachArrayItemTestStepRunner.ForEachArrayItemTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.variables.forEachArrayItemTestStepRunner.ForEachArrayItemTestStepRunner#logger)
- [props](../wiki/runners.variables.forEachArrayItemTestStepRunner.ForEachArrayItemTestStepRunner#props)

### Methods

- [run](../wiki/runners.variables.forEachArrayItemTestStepRunner.ForEachArrayItemTestStepRunner#run)

## Constructors

### constructor

• **new ForEachArrayItemTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`ForEachArrayItemTestStepRunnerProperties`](../wiki/runners.variables.forEachArrayItemTestStepRunner.ForEachArrayItemTestStepRunnerProperties) |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

[src/runners/variables/forEachArrayItemTestStepRunner.ts:32](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/variables/forEachArrayItemTestStepRunner.ts#L32)

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

[src/runners/variables/forEachArrayItemTestStepRunner.ts:31](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/variables/forEachArrayItemTestStepRunner.ts#L31)

___

### props

• `Protected` `Readonly` **props**: [`ForEachArrayItemTestStepRunnerProperties`](../wiki/runners.variables.forEachArrayItemTestStepRunner.ForEachArrayItemTestStepRunnerProperties)

#### Inherited from

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[props](../wiki/models.runners.iTestStepRunner.ITestStepRunner#props)

#### Defined in

[src/models/runners/iTestStepRunner.ts:25](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/iTestStepRunner.ts#L25)

## Methods

### run

▸ **run**(`state`): `Promise`<`void`\>

Test step entry point

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | [`TestRunState`](../wiki/models.runners.testRunState.TestRunState) | Current state |

#### Returns

`Promise`<`void`\>

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[run](../wiki/models.runners.iTestStepRunner.ITestStepRunner#run)

#### Defined in

[src/runners/variables/forEachArrayItemTestStepRunner.ts:42](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/variables/forEachArrayItemTestStepRunner.ts#L42)
