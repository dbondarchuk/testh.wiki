# Class: OpenBrowserTestStepRunner

[runners/browser/openBrowserTestStepRunner](../wiki/runners.browser.openBrowserTestStepRunner).OpenBrowserTestStepRunner

Opens a new browser

## Hierarchy

- [`ITestStepRunner`](../wiki/models.runners.iTestStepRunner.ITestStepRunner)<[`OpenBrowserTestStepRunnerProperties`](../wiki/runners.browser.openBrowserTestStepRunner.OpenBrowserTestStepRunnerProperties)\>

  ↳ **`OpenBrowserTestStepRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/runners.browser.openBrowserTestStepRunner.OpenBrowserTestStepRunner#constructor)

### Properties

- [logger](../wiki/runners.browser.openBrowserTestStepRunner.OpenBrowserTestStepRunner#logger)
- [props](../wiki/runners.browser.openBrowserTestStepRunner.OpenBrowserTestStepRunner#props)

### Methods

- [createWebDriverInstance](../wiki/runners.browser.openBrowserTestStepRunner.OpenBrowserTestStepRunner#createwebdriverinstance)
- [maximizeScreen](../wiki/runners.browser.openBrowserTestStepRunner.OpenBrowserTestStepRunner#maximizescreen)
- [run](../wiki/runners.browser.openBrowserTestStepRunner.OpenBrowserTestStepRunner#run)
- [setScreenSize](../wiki/runners.browser.openBrowserTestStepRunner.OpenBrowserTestStepRunner#setscreensize)

## Constructors

### constructor

• **new OpenBrowserTestStepRunner**(`props`, `loggerFactory`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`OpenBrowserTestStepRunnerProperties`](../wiki/runners.browser.openBrowserTestStepRunner.OpenBrowserTestStepRunnerProperties) |
| `loggerFactory` | [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory) |

#### Overrides

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

#### Defined in

[src/runners/browser/openBrowserTestStepRunner.ts:47](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/browser/openBrowserTestStepRunner.ts#L47)

## Properties

### logger

• `Private` `Readonly` **logger**: [`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

[src/runners/browser/openBrowserTestStepRunner.ts:45](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/browser/openBrowserTestStepRunner.ts#L45)

___

### props

• `Protected` `Readonly` **props**: [`OpenBrowserTestStepRunnerProperties`](../wiki/runners.browser.openBrowserTestStepRunner.OpenBrowserTestStepRunnerProperties)

#### Inherited from

[ITestStepRunner](../wiki/models.runners.iTestStepRunner.ITestStepRunner).[props](../wiki/models.runners.iTestStepRunner.ITestStepRunner#props)

#### Defined in

[src/models/runners/iTestStepRunner.ts:25](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/iTestStepRunner.ts#L25)

## Methods

### createWebDriverInstance

▸ `Private` **createWebDriverInstance**(): `Promise`<`WebDriver`\>

#### Returns

`Promise`<`WebDriver`\>

#### Defined in

[src/runners/browser/openBrowserTestStepRunner.ts:81](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/browser/openBrowserTestStepRunner.ts#L81)

___

### maximizeScreen

▸ `Private` **maximizeScreen**(`driver`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `driver` | `WebDriver` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/runners/browser/openBrowserTestStepRunner.ts:198](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/browser/openBrowserTestStepRunner.ts#L198)

___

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

[src/runners/browser/openBrowserTestStepRunner.ts:58](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/browser/openBrowserTestStepRunner.ts#L58)

___

### setScreenSize

▸ `Private` **setScreenSize**(`driver`, `width`, `height`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `driver` | `WebDriver` |
| `width` | `number` |
| `height` | `number` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/runners/browser/openBrowserTestStepRunner.ts:190](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/browser/openBrowserTestStepRunner.ts#L190)
