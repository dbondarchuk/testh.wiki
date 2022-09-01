# Class: OpenUrlTestStepRunner

[runners/navigation/openUrlTestStepRunner](../wiki/runners.navigation.openUrlTestStepRunner).OpenUrlTestStepRunner

Navigates to a given url

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`OpenUrlTestStepRunnerProperties`](../wiki/runners.navigation.openUrlTestStepRunner.OpenUrlTestStepRunnerProperties)\>

  ↳ **`OpenUrlTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.navigation.openUrlTestStepRunner.OpenUrlTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.navigation.openUrlTestStepRunner.OpenUrlTestStepRunner#logger)
- [props](../wiki/runners.navigation.openUrlTestStepRunner.OpenUrlTestStepRunner#props)

### Methods

- [run](../wiki/runners.navigation.openUrlTestStepRunner.OpenUrlTestStepRunner#run)

## Constructors

### constructor

• **new OpenUrlTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`OpenUrlTestStepRunnerProperties`](../wiki/runners.navigation.openUrlTestStepRunner.OpenUrlTestStepRunnerProperties) |
| `loggerFactory` | [`LoggerFactory`](../wiki/logger.loggerFactory.LoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

[src/runners/navigation/openUrlTestStepRunner.ts:23](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/navigation/openUrlTestStepRunner.ts#L23)

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

[src/runners/navigation/openUrlTestStepRunner.ts:21](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/navigation/openUrlTestStepRunner.ts#L21)

___

### props

• `Protected` `Readonly` **props**: [`OpenUrlTestStepRunnerProperties`](../wiki/runners.navigation.openUrlTestStepRunner.OpenUrlTestStepRunnerProperties)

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

[src/runners/navigation/openUrlTestStepRunner.ts:33](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/navigation/openUrlTestStepRunner.ts#L33)
