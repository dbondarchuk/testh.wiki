# Class: RunStepsTestStepRunner

[runners/steps/runStepsTestStepRunner](../wiki/runners.steps.runStepsTestStepRunner).RunStepsTestStepRunner

Runs specified test step for each of the elements of the selector.
Each element will be stored in variable ELEMENT

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`RunStepsTestStepRunnerProperties`](../wiki/runners.steps.runStepsTestStepRunner.RunStepsTestStepRunnerProperties)\>

  ↳ **`RunStepsTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.steps.runStepsTestStepRunner.RunStepsTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.steps.runStepsTestStepRunner.RunStepsTestStepRunner#logger)
- [props](../wiki/runners.steps.runStepsTestStepRunner.RunStepsTestStepRunner#props)

### Methods

- [run](../wiki/runners.steps.runStepsTestStepRunner.RunStepsTestStepRunner#run)

## Constructors

### constructor

• **new RunStepsTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`RunStepsTestStepRunnerProperties`](../wiki/runners.steps.runStepsTestStepRunner.RunStepsTestStepRunnerProperties) |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

src/runners/steps/runStepsTestStepRunner.ts:29

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

src/runners/steps/runStepsTestStepRunner.ts:28

___

### props

• `Protected` `Readonly` **props**: [`RunStepsTestStepRunnerProperties`](../wiki/runners.steps.runStepsTestStepRunner.RunStepsTestStepRunnerProperties)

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

src/runners/steps/runStepsTestStepRunner.ts:39
