# Class: ITestStepRunner<Props\>

[models/runners/iTestStepRunner](../wiki/models.runners.iTestStepRunner).ITestStepRunner

Base class for the test step runners

## Type parameters

| Name | Type |
| :------ | :------ |
| `Props` | extends [`ITestStepRunnerProperties`](../wiki/models.runners.iTestStepRunner#iteststeprunnerproperties) |

## Hierarchy

- **`ITestStepRunner`**

  ↳ [`OpenBrowserTestStepRunner`](../wiki/runners.browser.openBrowserTestStepRunner.OpenBrowserTestStepRunner)

  ↳ [`CheckElementTextTestStepRunner`](../wiki/runners.checks.checkElementTextTestStepRunner.CheckElementTextTestStepRunner)

  ↳ [`CompareNumbersTestStepRunner`](../wiki/runners.checks.compareNumbersTestStepRunner.CompareNumbersTestStepRunner)

  ↳ [`CompareStringsTestStepRunner`](../wiki/runners.checks.compareStringsTestStepRunner.CompareStringsTestStepRunner)

  ↳ [`OpenUrlTestStepRunner`](../wiki/runners.navigation.openUrlTestStepRunner.OpenUrlTestStepRunner)

  ↳ [`MakeScreenshotTestStepRunner`](../wiki/runners.screenshot.makeScreenshotTestStepRunner.MakeScreenshotTestStepRunner)

  ↳ [`RunStepsTestStepRunner`](../wiki/runners.steps.runStepsTestStepRunner.RunStepsTestStepRunner)

  ↳ [`AddToArrayVariableTestStepRunner`](../wiki/runners.variables.addToArrayVariableTestStepRunner.AddToArrayVariableTestStepRunner)

  ↳ [`ForEachArrayItemTestStepRunner`](../wiki/runners.variables.forEachArrayItemTestStepRunner.ForEachArrayItemTestStepRunner)

  ↳ [`SetVariableTestStepRunner`](../wiki/runners.variables.setVariableTestStepRunner.SetVariableTestStepRunner)

  ↳ [`WaitForElementToBeInteractableTestStepRunner`](../wiki/runners.waits.waitForElementToBeInteractableTestStepRunner.WaitForElementToBeInteractableTestStepRunner)

  ↳ [`WaitForElementToBeNotPresentTestStepRunner`](../wiki/runners.waits.waitForElementToBeNotPresentTestStepRunner.WaitForElementToBeNotPresentTestStepRunner)

  ↳ [`WaitForElementToBePresentTestStepRunner`](../wiki/runners.waits.waitForElementToBePresentTestStepRunner.WaitForElementToBePresentTestStepRunner)

  ↳ [`WaitForElementToBeVisibleTestStepRunner`](../wiki/runners.waits.waitForElementToBeVisibleTestStepRunner.WaitForElementToBeVisibleTestStepRunner)

  ↳ [`ClickOnElementTestStepRunner`](../wiki/runners.webElementActions.clickOnElementTestStepRunner.ClickOnElementTestStepRunner)

  ↳ [`ForEachElementTestStepRunner`](../wiki/runners.webElementActions.forEachElementTestStepRunner.ForEachElementTestStepRunner)

  ↳ [`GetElementTextTestStepRunner`](../wiki/runners.webElementActions.getElementTextTestStepRunner.GetElementTextTestStepRunner)

  ↳ [`InputTextTestStepRunner`](../wiki/runners.webElementActions.inputTextTestStepRunner.InputTextTestStepRunner)

## Table of contents

### Constructors

- [constructor](../wiki/models.runners.iTestStepRunner.ITestStepRunner#constructor)

### Properties

- [props](../wiki/models.runners.iTestStepRunner.ITestStepRunner#props)

### Methods

- [run](../wiki/models.runners.iTestStepRunner.ITestStepRunner#run)

## Constructors

### constructor

• **new ITestStepRunner**<`Props`\>(`props`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Props` | extends [`ITestStepRunnerProperties`](../wiki/models.runners.iTestStepRunner#iteststeprunnerproperties) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `props` | `Props` | Properties |

#### Defined in

[src/models/runners/iTestStepRunner.ts:25](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/iTestStepRunner.ts#L25)

## Properties

### props

• `Protected` `Readonly` **props**: `Props`

#### Defined in

[src/models/runners/iTestStepRunner.ts:25](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/iTestStepRunner.ts#L25)

## Methods

### run

▸ `Abstract` **run**(`state`, `step`): `Promise`<`void`\>

Test step entry point

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | [`TestRunState`](../wiki/models.runners.testRunState.TestRunState) | Current state |
| `step` | [`TestStep`](../wiki/models.tests.testStep.TestStep) | Test step |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/models/runners/iTestStepRunner.ts:32](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/iTestStepRunner.ts#L32)
