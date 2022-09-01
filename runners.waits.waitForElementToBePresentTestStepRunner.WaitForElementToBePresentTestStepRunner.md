# Class: WaitForElementToBePresentTestStepRunner

[runners/waits/waitForElementToBePresentTestStepRunner](../wiki/runners.waits.waitForElementToBePresentTestStepRunner).WaitForElementToBePresentTestStepRunner

Waits for a web element to be present

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`WaitForElementToBePresentTestStepRunnerProperties`](../wiki/runners.waits.waitForElementToBePresentTestStepRunner.WaitForElementToBePresentTestStepRunnerProperties)\>

  ↳ **`WaitForElementToBePresentTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.waits.waitForElementToBePresentTestStepRunner.WaitForElementToBePresentTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.waits.waitForElementToBePresentTestStepRunner.WaitForElementToBePresentTestStepRunner#logger)
- [props](../wiki/runners.waits.waitForElementToBePresentTestStepRunner.WaitForElementToBePresentTestStepRunner#props)

### Methods

- [run](../wiki/runners.waits.waitForElementToBePresentTestStepRunner.WaitForElementToBePresentTestStepRunner#run)

## Constructors

### constructor

• **new WaitForElementToBePresentTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`WaitForElementToBePresentTestStepRunnerProperties`](../wiki/runners.waits.waitForElementToBePresentTestStepRunner.WaitForElementToBePresentTestStepRunnerProperties) |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

[src/runners/waits/waitForElementToBePresentTestStepRunner.ts:32](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/waits/waitForElementToBePresentTestStepRunner.ts#L32)

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

[src/runners/waits/waitForElementToBePresentTestStepRunner.ts:31](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/waits/waitForElementToBePresentTestStepRunner.ts#L31)

___

### props

• `Protected` `Readonly` **props**: [`WaitForElementToBePresentTestStepRunnerProperties`](../wiki/runners.waits.waitForElementToBePresentTestStepRunner.WaitForElementToBePresentTestStepRunnerProperties)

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

[src/runners/waits/waitForElementToBePresentTestStepRunner.ts:42](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/waits/waitForElementToBePresentTestStepRunner.ts#L42)
