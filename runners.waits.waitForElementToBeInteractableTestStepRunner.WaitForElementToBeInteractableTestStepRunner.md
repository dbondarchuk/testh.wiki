# Class: WaitForElementToBeInteractableTestStepRunner

[runners/waits/waitForElementToBeInteractableTestStepRunner](../wiki/runners.waits.waitForElementToBeInteractableTestStepRunner).WaitForElementToBeInteractableTestStepRunner

Waits for a web element to be interactable

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`WaitForElementToBeInteractableTestStepRunnerProperties`](../wiki/runners.waits.waitForElementToBeInteractableTestStepRunner.WaitForElementToBeInteractableTestStepRunnerProperties)\>

  ↳ **`WaitForElementToBeInteractableTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.waits.waitForElementToBeInteractableTestStepRunner.WaitForElementToBeInteractableTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.waits.waitForElementToBeInteractableTestStepRunner.WaitForElementToBeInteractableTestStepRunner#logger)
- [props](../wiki/runners.waits.waitForElementToBeInteractableTestStepRunner.WaitForElementToBeInteractableTestStepRunner#props)

### Methods

- [run](../wiki/runners.waits.waitForElementToBeInteractableTestStepRunner.WaitForElementToBeInteractableTestStepRunner#run)

## Constructors

### constructor

• **new WaitForElementToBeInteractableTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`WaitForElementToBeInteractableTestStepRunnerProperties`](../wiki/runners.waits.waitForElementToBeInteractableTestStepRunner.WaitForElementToBeInteractableTestStepRunnerProperties) |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

[src/runners/waits/waitForElementToBeInteractableTestStepRunner.ts:30](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/waits/waitForElementToBeInteractableTestStepRunner.ts#L30)

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

[src/runners/waits/waitForElementToBeInteractableTestStepRunner.ts:29](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/waits/waitForElementToBeInteractableTestStepRunner.ts#L29)

___

### props

• `Protected` `Readonly` **props**: [`WaitForElementToBeInteractableTestStepRunnerProperties`](../wiki/runners.waits.waitForElementToBeInteractableTestStepRunner.WaitForElementToBeInteractableTestStepRunnerProperties)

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

[src/runners/waits/waitForElementToBeInteractableTestStepRunner.ts:41](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/waits/waitForElementToBeInteractableTestStepRunner.ts#L41)
