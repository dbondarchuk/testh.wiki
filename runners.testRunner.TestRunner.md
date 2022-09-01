# Class: TestRunner

[runners/testRunner](../wiki/runners.testRunner).TestRunner

## Table of contents

### Constructors

- [constructor](../wiki/runners.testRunner.TestRunner#constructor)

### Properties

- [state](../wiki/runners.testRunner.TestRunner#state)
- [test](../wiki/runners.testRunner.TestRunner#test)

### Methods

- [run](../wiki/runners.testRunner.TestRunner#run)

## Constructors

### constructor

• **new TestRunner**(`test`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `test` | [`Test`](../wiki/models.tests.test.Test) |

#### Defined in

[src/runners/testRunner.ts:13](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/testRunner.ts#L13)

## Properties

### state

• `Protected` `Readonly` **state**: [`TestRunState`](../wiki/models.runners.testRunState.TestRunState)

#### Defined in

[src/runners/testRunner.ts:10](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/testRunner.ts#L10)

___

### test

• `Protected` `Readonly` **test**: [`Test`](../wiki/models.tests.test.Test)

#### Defined in

[src/runners/testRunner.ts:11](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/testRunner.ts#L11)

## Methods

### run

▸ **run**(): `Promise`<`boolean`\>

#### Returns

`Promise`<`boolean`\>

#### Defined in

[src/runners/testRunner.ts:18](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/runners/testRunner.ts#L18)
