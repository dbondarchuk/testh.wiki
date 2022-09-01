# Class: GetElementTextTestStepRunner

[runners/webElementActions/getElementTextTestStepRunner](../wiki/runners.webElementActions.getElementTextTestStepRunner).GetElementTextTestStepRunner

Gets a web element text and stores it into a variable

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`GetElementTextTestStepRunnerProperties`](../wiki/runners.webElementActions.getElementTextTestStepRunner.GetElementTextTestStepRunnerProperties)\>

  ↳ **`GetElementTextTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.webElementActions.getElementTextTestStepRunner.GetElementTextTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.webElementActions.getElementTextTestStepRunner.GetElementTextTestStepRunner#logger)
- [props](../wiki/runners.webElementActions.getElementTextTestStepRunner.GetElementTextTestStepRunner#props)

### Methods

- [run](../wiki/runners.webElementActions.getElementTextTestStepRunner.GetElementTextTestStepRunner#run)

## Constructors

### constructor

• **new GetElementTextTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`GetElementTextTestStepRunnerProperties`](../wiki/runners.webElementActions.getElementTextTestStepRunner.GetElementTextTestStepRunnerProperties) |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

[src/runners/webElementActions/getElementTextTestStepRunner.ts:31](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/webElementActions/getElementTextTestStepRunner.ts#L31)

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

[src/runners/webElementActions/getElementTextTestStepRunner.ts:30](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/webElementActions/getElementTextTestStepRunner.ts#L30)

___

### props

• `Protected` `Readonly` **props**: [`GetElementTextTestStepRunnerProperties`](../wiki/runners.webElementActions.getElementTextTestStepRunner.GetElementTextTestStepRunnerProperties)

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

[src/runners/webElementActions/getElementTextTestStepRunner.ts:41](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/webElementActions/getElementTextTestStepRunner.ts#L41)
