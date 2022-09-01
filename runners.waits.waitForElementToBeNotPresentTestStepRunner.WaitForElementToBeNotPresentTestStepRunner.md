# Class: WaitForElementToBeNotPresentTestStepRunner

[runners/waits/waitForElementToBeNotPresentTestStepRunner](../wiki/runners.waits.waitForElementToBeNotPresentTestStepRunner).WaitForElementToBeNotPresentTestStepRunner

Waits for a web element to be not present

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`WaitForElementToBeNotPresentTestStepRunnerProperties`](../wiki/runners.waits.waitForElementToBeNotPresentTestStepRunner.WaitForElementToBeNotPresentTestStepRunnerProperties)\>

  ↳ **`WaitForElementToBeNotPresentTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.waits.waitForElementToBeNotPresentTestStepRunner.WaitForElementToBeNotPresentTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.waits.waitForElementToBeNotPresentTestStepRunner.WaitForElementToBeNotPresentTestStepRunner#logger)
- [props](../wiki/runners.waits.waitForElementToBeNotPresentTestStepRunner.WaitForElementToBeNotPresentTestStepRunner#props)

### Methods

- [run](../wiki/runners.waits.waitForElementToBeNotPresentTestStepRunner.WaitForElementToBeNotPresentTestStepRunner#run)

## Constructors

### constructor

• **new WaitForElementToBeNotPresentTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`WaitForElementToBeNotPresentTestStepRunnerProperties`](../wiki/runners.waits.waitForElementToBeNotPresentTestStepRunner.WaitForElementToBeNotPresentTestStepRunnerProperties) |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

[src/runners/waits/waitForElementToBeNotPresentTestStepRunner.ts:31](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/waits/waitForElementToBeNotPresentTestStepRunner.ts#L31)

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

[src/runners/waits/waitForElementToBeNotPresentTestStepRunner.ts:30](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/waits/waitForElementToBeNotPresentTestStepRunner.ts#L30)

___

### props

• `Protected` `Readonly` **props**: [`WaitForElementToBeNotPresentTestStepRunnerProperties`](../wiki/runners.waits.waitForElementToBeNotPresentTestStepRunner.WaitForElementToBeNotPresentTestStepRunnerProperties)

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

[src/runners/waits/waitForElementToBeNotPresentTestStepRunner.ts:41](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/waits/waitForElementToBeNotPresentTestStepRunner.ts#L41)
