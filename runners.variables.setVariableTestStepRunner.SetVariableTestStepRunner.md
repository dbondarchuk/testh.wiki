# Class: SetVariableTestStepRunner

[runners/variables/setVariableTestStepRunner](../wiki/runners.variables.setVariableTestStepRunner).SetVariableTestStepRunner

Sets a value into a variable

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`SetVariableTestStepRunnerProperties`](../wiki/runners.variables.setVariableTestStepRunner.SetVariableTestStepRunnerProperties)\>

  ↳ **`SetVariableTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.variables.setVariableTestStepRunner.SetVariableTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.variables.setVariableTestStepRunner.SetVariableTestStepRunner#logger)
- [props](../wiki/runners.variables.setVariableTestStepRunner.SetVariableTestStepRunner#props)

### Methods

- [run](../wiki/runners.variables.setVariableTestStepRunner.SetVariableTestStepRunner#run)

## Constructors

### constructor

• **new SetVariableTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`SetVariableTestStepRunnerProperties`](../wiki/runners.variables.setVariableTestStepRunner.SetVariableTestStepRunnerProperties) |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

[src/runners/variables/setVariableTestStepRunner.ts:24](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/variables/setVariableTestStepRunner.ts#L24)

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

[src/runners/variables/setVariableTestStepRunner.ts:23](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/variables/setVariableTestStepRunner.ts#L23)

___

### props

• `Protected` `Readonly` **props**: [`SetVariableTestStepRunnerProperties`](../wiki/runners.variables.setVariableTestStepRunner.SetVariableTestStepRunnerProperties)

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

[src/runners/variables/setVariableTestStepRunner.ts:34](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/variables/setVariableTestStepRunner.ts#L34)
