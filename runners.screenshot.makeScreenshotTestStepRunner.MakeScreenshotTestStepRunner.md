# Class: MakeScreenshotTestStepRunner

[runners/screenshot/makeScreenshotTestStepRunner](../wiki/runners.screenshot.makeScreenshotTestStepRunner).MakeScreenshotTestStepRunner

Waits for a web element to be present

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`MakeScreenshotTestStepRunnerProperties`](../wiki/runners.screenshot.makeScreenshotTestStepRunner.MakeScreenshotTestStepRunnerProperties)\>

  ↳ **`MakeScreenshotTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.screenshot.makeScreenshotTestStepRunner.MakeScreenshotTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.screenshot.makeScreenshotTestStepRunner.MakeScreenshotTestStepRunner#logger)
- [props](../wiki/runners.screenshot.makeScreenshotTestStepRunner.MakeScreenshotTestStepRunner#props)

### Methods

- [run](../wiki/runners.screenshot.makeScreenshotTestStepRunner.MakeScreenshotTestStepRunner#run)
- [writeScreenshot](../wiki/runners.screenshot.makeScreenshotTestStepRunner.MakeScreenshotTestStepRunner#writescreenshot)

## Constructors

### constructor

• **new MakeScreenshotTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`MakeScreenshotTestStepRunnerProperties`](../wiki/runners.screenshot.makeScreenshotTestStepRunner.MakeScreenshotTestStepRunnerProperties) |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

[src/runners/screenshot/makeScreenshotTestStepRunner.ts:34](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/screenshot/makeScreenshotTestStepRunner.ts#L34)

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

[src/runners/screenshot/makeScreenshotTestStepRunner.ts:33](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/screenshot/makeScreenshotTestStepRunner.ts#L33)

___

### props

• `Protected` `Readonly` **props**: [`MakeScreenshotTestStepRunnerProperties`](../wiki/runners.screenshot.makeScreenshotTestStepRunner.MakeScreenshotTestStepRunnerProperties)

#### Inherited from

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[props](../wiki/models.runners.iTestStepRunner.ITestStepRunner#props)

#### Defined in

[src/models/runners/iTestStepRunner.ts:25](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/iTestStepRunner.ts#L25)

## Methods

### run

▸ **run**(`state`, `step`): `Promise`<`void`\>

Test step entry point

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | [`TestRunState`](../wiki/models.runners.testRunState.TestRunState) | Current state |
| `step` | [`TestStep`](../wiki/models.tests.testStep.TestStep) | Test step |

#### Returns

`Promise`<`void`\>

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[run](../wiki/models.runners.iTestStepRunner.ITestStepRunner#run)

#### Defined in

[src/runners/screenshot/makeScreenshotTestStepRunner.ts:44](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/screenshot/makeScreenshotTestStepRunner.ts#L44)

___

### writeScreenshot

▸ `Private` **writeScreenshot**(`data`, `pathToFile`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `string` |
| `pathToFile` | `string` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/runners/screenshot/makeScreenshotTestStepRunner.ts:79](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/screenshot/makeScreenshotTestStepRunner.ts#L79)
