# Class: WaitForElementToBeVisibleTestStepRunner

[runners/waits/waitForElementToBeVisibleTestStepRunner](../wiki/runners.waits.waitForElementToBeVisibleTestStepRunner).WaitForElementToBeVisibleTestStepRunner

Waits for a web element to be present

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`WaitForElementToBeVisibleTestStepRunnerProperties`](../wiki/runners.waits.waitForElementToBeVisibleTestStepRunner.WaitForElementToBeVisibleTestStepRunnerProperties)\>

  ↳ **`WaitForElementToBeVisibleTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.waits.waitForElementToBeVisibleTestStepRunner.WaitForElementToBeVisibleTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.waits.waitForElementToBeVisibleTestStepRunner.WaitForElementToBeVisibleTestStepRunner#logger)
- [props](../wiki/runners.waits.waitForElementToBeVisibleTestStepRunner.WaitForElementToBeVisibleTestStepRunner#props)

### Methods

- [run](../wiki/runners.waits.waitForElementToBeVisibleTestStepRunner.WaitForElementToBeVisibleTestStepRunner#run)

## Constructors

### constructor

• **new WaitForElementToBeVisibleTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`WaitForElementToBeVisibleTestStepRunnerProperties`](../wiki/runners.waits.waitForElementToBeVisibleTestStepRunner.WaitForElementToBeVisibleTestStepRunnerProperties) |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

[src/runners/waits/waitForElementToBeVisibleTestStepRunner.ts:31](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/waits/waitForElementToBeVisibleTestStepRunner.ts#L31)

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

[src/runners/waits/waitForElementToBeVisibleTestStepRunner.ts:30](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/waits/waitForElementToBeVisibleTestStepRunner.ts#L30)

___

### props

• `Protected` `Readonly` **props**: [`WaitForElementToBeVisibleTestStepRunnerProperties`](../wiki/runners.waits.waitForElementToBeVisibleTestStepRunner.WaitForElementToBeVisibleTestStepRunnerProperties)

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

[src/runners/waits/waitForElementToBeVisibleTestStepRunner.ts:41](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/waits/waitForElementToBeVisibleTestStepRunner.ts#L41)
