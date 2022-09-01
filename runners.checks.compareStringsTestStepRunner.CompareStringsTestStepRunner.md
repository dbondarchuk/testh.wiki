# Class: CompareStringsTestStepRunner

[runners/checks/compareStringsTestStepRunner](../wiki/runners.checks.compareStringsTestStepRunner).CompareStringsTestStepRunner

Compares two strings

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`CompareStringsTestStepRunnerProperties`](../wiki/runners.checks.compareStringsTestStepRunner.CompareStringsTestStepRunnerProperties)\>

  ↳ **`CompareStringsTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.checks.compareStringsTestStepRunner.CompareStringsTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.checks.compareStringsTestStepRunner.CompareStringsTestStepRunner#logger)
- [props](../wiki/runners.checks.compareStringsTestStepRunner.CompareStringsTestStepRunner#props)

### Methods

- [run](../wiki/runners.checks.compareStringsTestStepRunner.CompareStringsTestStepRunner#run)

## Constructors

### constructor

• **new CompareStringsTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`CompareStringsTestStepRunnerProperties`](../wiki/runners.checks.compareStringsTestStepRunner.CompareStringsTestStepRunnerProperties) |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

src/runners/checks/compareStringsTestStepRunner.ts:29

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

src/runners/checks/compareStringsTestStepRunner.ts:28

___

### props

• `Protected` `Readonly` **props**: [`CompareStringsTestStepRunnerProperties`](../wiki/runners.checks.compareStringsTestStepRunner.CompareStringsTestStepRunnerProperties)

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

src/runners/checks/compareStringsTestStepRunner.ts:39
