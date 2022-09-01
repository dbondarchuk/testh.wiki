# Class: CheckElementTextTestStepRunner

[runners/checks/checkElementTextTestStepRunner](../wiki/runners.checks.checkElementTextTestStepRunner).CheckElementTextTestStepRunner

Checks a web element text

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`CheckElementTextTestStepRunnerProperties`](../wiki/runners.checks.checkElementTextTestStepRunner.CheckElementTextTestStepRunnerProperties)\>

  ↳ **`CheckElementTextTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.checks.checkElementTextTestStepRunner.CheckElementTextTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.checks.checkElementTextTestStepRunner.CheckElementTextTestStepRunner#logger)
- [props](../wiki/runners.checks.checkElementTextTestStepRunner.CheckElementTextTestStepRunner#props)

### Methods

- [run](../wiki/runners.checks.checkElementTextTestStepRunner.CheckElementTextTestStepRunner#run)

## Constructors

### constructor

• **new CheckElementTextTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`CheckElementTextTestStepRunnerProperties`](../wiki/runners.checks.checkElementTextTestStepRunner.CheckElementTextTestStepRunnerProperties) |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

[src/runners/checks/checkElementTextTestStepRunner.ts:31](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/checks/checkElementTextTestStepRunner.ts#L31)

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

[src/runners/checks/checkElementTextTestStepRunner.ts:30](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/checks/checkElementTextTestStepRunner.ts#L30)

___

### props

• `Protected` `Readonly` **props**: [`CheckElementTextTestStepRunnerProperties`](../wiki/runners.checks.checkElementTextTestStepRunner.CheckElementTextTestStepRunnerProperties)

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

[src/runners/checks/checkElementTextTestStepRunner.ts:41](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/checks/checkElementTextTestStepRunner.ts#L41)
