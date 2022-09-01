# Class: ForEachElementTestStepRunner

[runners/webElementActions/forEachElementTestStepRunner](../wiki/runners.webElementActions.forEachElementTestStepRunner).ForEachElementTestStepRunner

Runs specified test step for each of the elements of the selector.
Each element will be stored in variable ELEMENT

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`ForEachElementTestStepRunnerProperties`](../wiki/runners.webElementActions.forEachElementTestStepRunner.ForEachElementTestStepRunnerProperties)\>

  ↳ **`ForEachElementTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.webElementActions.forEachElementTestStepRunner.ForEachElementTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.webElementActions.forEachElementTestStepRunner.ForEachElementTestStepRunner#logger)
- [props](../wiki/runners.webElementActions.forEachElementTestStepRunner.ForEachElementTestStepRunner#props)

### Methods

- [run](../wiki/runners.webElementActions.forEachElementTestStepRunner.ForEachElementTestStepRunner#run)

## Constructors

### constructor

• **new ForEachElementTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`ForEachElementTestStepRunnerProperties`](../wiki/runners.webElementActions.forEachElementTestStepRunner.ForEachElementTestStepRunnerProperties) |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

[src/runners/webElementActions/forEachElementTestStepRunner.ts:32](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/webElementActions/forEachElementTestStepRunner.ts#L32)

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

[src/runners/webElementActions/forEachElementTestStepRunner.ts:31](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/webElementActions/forEachElementTestStepRunner.ts#L31)

___

### props

• `Protected` `Readonly` **props**: [`ForEachElementTestStepRunnerProperties`](../wiki/runners.webElementActions.forEachElementTestStepRunner.ForEachElementTestStepRunnerProperties)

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

[src/runners/webElementActions/forEachElementTestStepRunner.ts:42](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/webElementActions/forEachElementTestStepRunner.ts#L42)
