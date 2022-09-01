# Module: helpers/steps/stepsRunner

## Table of contents

### Functions

- [runTestSteps](../wiki/helpers.steps.stepsRunner#runteststeps)

## Functions

### runTestSteps

▸ **runTestSteps**(`steps`, `state`, `logger`, `loggerFactory`, `stepNumberFn`): `Promise`<`void`\>

Helper to run test steps

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `steps` | [`TestSteps`](../wiki/models.tests.testStep.TestSteps) | Test steps |
| `state` | [`TestRunState`](../wiki/models.runners.testRunState.TestRunState) | Current state |
| `logger` | [`ILogger`](../wiki/models.logger.iLogger.ILogger) | Logger |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) | Logger factory |
| `stepNumberFn` | (`stepNumber`: `number`) => `string` \| `number` | Function to get step number |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/helpers/steps/stepsRunner.ts:19](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/steps/stepsRunner.ts#L19)
