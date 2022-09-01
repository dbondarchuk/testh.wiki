# Class: AddToArrayVariableTestStepRunner

[runners/variables/addToArrayVariableTestStepRunner](../wiki/runners.variables.addToArrayVariableTestStepRunner).AddToArrayVariableTestStepRunner

Sets a value into a variable

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`AddToArrayVariableTestStepRunnerProperties`](../wiki/runners.variables.addToArrayVariableTestStepRunner.AddToArrayVariableTestStepRunnerProperties)\>

  ↳ **`AddToArrayVariableTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.variables.addToArrayVariableTestStepRunner.AddToArrayVariableTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.variables.addToArrayVariableTestStepRunner.AddToArrayVariableTestStepRunner#logger)
- [props](../wiki/runners.variables.addToArrayVariableTestStepRunner.AddToArrayVariableTestStepRunner#props)

### Methods

- [run](../wiki/runners.variables.addToArrayVariableTestStepRunner.AddToArrayVariableTestStepRunner#run)

## Constructors

### constructor

• **new AddToArrayVariableTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`AddToArrayVariableTestStepRunnerProperties`](../wiki/runners.variables.addToArrayVariableTestStepRunner.AddToArrayVariableTestStepRunnerProperties) |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

[src/runners/variables/addToArrayVariableTestStepRunner.ts:24](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/variables/addToArrayVariableTestStepRunner.ts#L24)

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

[src/runners/variables/addToArrayVariableTestStepRunner.ts:23](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/variables/addToArrayVariableTestStepRunner.ts#L23)

___

### props

• `Protected` `Readonly` **props**: [`AddToArrayVariableTestStepRunnerProperties`](../wiki/runners.variables.addToArrayVariableTestStepRunner.AddToArrayVariableTestStepRunnerProperties)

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

[src/runners/variables/addToArrayVariableTestStepRunner.ts:34](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/variables/addToArrayVariableTestStepRunner.ts#L34)
