# Class: InputTextTestStepRunner

[runners/webElementActions/inputTextTestStepRunner](../wiki/runners.webElementActions.inputTextTestStepRunner).InputTextTestStepRunner

Inputs text into the web element

**`Properties`**

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`InputTextTestStepRunnerProperties`](../wiki/runners.webElementActions.inputTextTestStepRunner.InputTextTestStepRunnerProperties)\>

  ↳ **`InputTextTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.webElementActions.inputTextTestStepRunner.InputTextTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.webElementActions.inputTextTestStepRunner.InputTextTestStepRunner#logger)
- [props](../wiki/runners.webElementActions.inputTextTestStepRunner.InputTextTestStepRunner#props)

### Methods

- [run](../wiki/runners.webElementActions.inputTextTestStepRunner.InputTextTestStepRunner#run)

## Constructors

### constructor

• **new InputTextTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`InputTextTestStepRunnerProperties`](../wiki/runners.webElementActions.inputTextTestStepRunner.InputTextTestStepRunnerProperties) |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

[src/runners/webElementActions/inputTextTestStepRunner.ts:44](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/webElementActions/inputTextTestStepRunner.ts#L44)

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

[src/runners/webElementActions/inputTextTestStepRunner.ts:43](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/webElementActions/inputTextTestStepRunner.ts#L43)

___

### props

• `Protected` `Readonly` **props**: [`InputTextTestStepRunnerProperties`](../wiki/runners.webElementActions.inputTextTestStepRunner.InputTextTestStepRunnerProperties)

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

[src/runners/webElementActions/inputTextTestStepRunner.ts:54](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/webElementActions/inputTextTestStepRunner.ts#L54)
