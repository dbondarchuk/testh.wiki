# Class: CompareNumbersTestStepRunner

[runners/checks/compareNumbersTestStepRunner](../wiki/runners.checks.compareNumbersTestStepRunner).CompareNumbersTestStepRunner

Compares two numbers

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`CompareNumbersTestStepRunnerProperties`](../wiki/runners.checks.compareNumbersTestStepRunner.CompareNumbersTestStepRunnerProperties)\>

  ↳ **`CompareNumbersTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.checks.compareNumbersTestStepRunner.CompareNumbersTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.checks.compareNumbersTestStepRunner.CompareNumbersTestStepRunner#logger)
- [props](../wiki/runners.checks.compareNumbersTestStepRunner.CompareNumbersTestStepRunner#props)

### Methods

- [run](../wiki/runners.checks.compareNumbersTestStepRunner.CompareNumbersTestStepRunner#run)

## Constructors

### constructor

• **new CompareNumbersTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`CompareNumbersTestStepRunnerProperties`](../wiki/runners.checks.compareNumbersTestStepRunner.CompareNumbersTestStepRunnerProperties) |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

[src/runners/checks/compareNumbersTestStepRunner.ts:29](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/checks/compareNumbersTestStepRunner.ts#L29)

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

[src/runners/checks/compareNumbersTestStepRunner.ts:28](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/checks/compareNumbersTestStepRunner.ts#L28)

___

### props

• `Protected` `Readonly` **props**: [`CompareNumbersTestStepRunnerProperties`](../wiki/runners.checks.compareNumbersTestStepRunner.CompareNumbersTestStepRunnerProperties)

#### Inherited from

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[props](../wiki/models.runners.iTestStepRunner.ITestStepRunner#props)

#### Defined in

[src/models/runners/iTestStepRunner.ts:25](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/iTestStepRunner.ts#L25)

## Methods

### run

▸ **run**(`_`): `Promise`<`void`\>

Test step entry point

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `_` | [`TestRunState`](../wiki/models.runners.testRunState.TestRunState) | Current state |

#### Returns

`Promise`<`void`\>

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[run](../wiki/models.runners.iTestStepRunner.ITestStepRunner#run)

#### Defined in

[src/runners/checks/compareNumbersTestStepRunner.ts:39](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/checks/compareNumbersTestStepRunner.ts#L39)
