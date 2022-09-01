# Class: ClickOnElementTestStepRunner

[runners/webElementActions/clickOnElementTestStepRunner](../wiki/runners.webElementActions.clickOnElementTestStepRunner).ClickOnElementTestStepRunner

Clicks on a web element

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`ClickOnElementTestStepRunnerProperties`](../wiki/runners.webElementActions.clickOnElementTestStepRunner.ClickOnElementTestStepRunnerProperties)\>

  ↳ **`ClickOnElementTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.webElementActions.clickOnElementTestStepRunner.ClickOnElementTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.webElementActions.clickOnElementTestStepRunner.ClickOnElementTestStepRunner#logger)
- [props](../wiki/runners.webElementActions.clickOnElementTestStepRunner.ClickOnElementTestStepRunner#props)

### Methods

- [run](../wiki/runners.webElementActions.clickOnElementTestStepRunner.ClickOnElementTestStepRunner#run)

## Constructors

### constructor

• **new ClickOnElementTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`ClickOnElementTestStepRunnerProperties`](../wiki/runners.webElementActions.clickOnElementTestStepRunner.ClickOnElementTestStepRunnerProperties) |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

[src/runners/webElementActions/clickOnElementTestStepRunner.ts:27](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/webElementActions/clickOnElementTestStepRunner.ts#L27)

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

[src/runners/webElementActions/clickOnElementTestStepRunner.ts:26](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/webElementActions/clickOnElementTestStepRunner.ts#L26)

___

### props

• `Protected` `Readonly` **props**: [`ClickOnElementTestStepRunnerProperties`](../wiki/runners.webElementActions.clickOnElementTestStepRunner.ClickOnElementTestStepRunnerProperties)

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

[src/runners/webElementActions/clickOnElementTestStepRunner.ts:37](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/webElementActions/clickOnElementTestStepRunner.ts#L37)
