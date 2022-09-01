# Class: TestRunState

[models/runners/testRunState](../wiki/models.runners.testRunState).TestRunState

Describes a current state of the run

## Table of contents

### Constructors

- [constructor](../wiki/models.runners.testRunState.TestRunState#constructor)

### Properties

- [\_currentDriverIndex](../wiki/models.runners.testRunState.TestRunState#_currentdriverindex)
- [\_drivers](../wiki/models.runners.testRunState.TestRunState#_drivers)
- [\_testName](../wiki/models.runners.testRunState.TestRunState#_testname)
- [\_variables](../wiki/models.runners.testRunState.TestRunState#_variables)

### Accessors

- [currentDriver](../wiki/models.runners.testRunState.TestRunState#currentdriver)
- [currentDriverIndex](../wiki/models.runners.testRunState.TestRunState#currentdriverindex)
- [driversCount](../wiki/models.runners.testRunState.TestRunState#driverscount)
- [testName](../wiki/models.runners.testRunState.TestRunState#testname)
- [variables](../wiki/models.runners.testRunState.TestRunState#variables)

### Methods

- [addDriver](../wiki/models.runners.testRunState.TestRunState#adddriver)
- [removeAllDrivers](../wiki/models.runners.testRunState.TestRunState#removealldrivers)
- [removeCurrentDriver](../wiki/models.runners.testRunState.TestRunState#removecurrentdriver)
- [removeDriver](../wiki/models.runners.testRunState.TestRunState#removedriver)
- [switchToDriver](../wiki/models.runners.testRunState.TestRunState#switchtodriver)

## Constructors

### constructor

• **new TestRunState**(`test`)

Creates a new instance

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `test` | [`Test`](../wiki/models.tests.test.Test) | Test which is been executed |

#### Defined in

[src/models/runners/testRunState.ts:20](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testRunState.ts#L20)

## Properties

### \_currentDriverIndex

• `Private` **\_currentDriverIndex**: `number` = `-1`

#### Defined in

[src/models/runners/testRunState.ts:14](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testRunState.ts#L14)

___

### \_drivers

• `Private` `Readonly` **\_drivers**: `WebDriver`[] = `[]`

#### Defined in

[src/models/runners/testRunState.ts:10](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testRunState.ts#L10)

___

### \_testName

• `Private` `Readonly` **\_testName**: `string`

#### Defined in

[src/models/runners/testRunState.ts:12](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testRunState.ts#L12)

___

### \_variables

• `Private` `Readonly` **\_variables**: [`VariablesContainer`](../wiki/models.variables.variablesContainer.VariablesContainer)

#### Defined in

[src/models/runners/testRunState.ts:11](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testRunState.ts#L11)

## Accessors

### currentDriver

• `get` **currentDriver**(): `WebDriver`

Gets current driver

**`Throws`**

When no driver was initialized

#### Returns

`WebDriver`

Current driver

#### Defined in

[src/models/runners/testRunState.ts:44](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testRunState.ts#L44)

___

### currentDriverIndex

• `get` **currentDriverIndex**(): `number`

Gets current driver index

#### Returns

`number`

#### Defined in

[src/models/runners/testRunState.ts:74](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testRunState.ts#L74)

___

### driversCount

• `get` **driversCount**(): `number`

Gets number of drivers

#### Returns

`number`

#### Defined in

[src/models/runners/testRunState.ts:81](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testRunState.ts#L81)

___

### testName

• `get` **testName**(): `string`

Gets test name

#### Returns

`string`

#### Defined in

[src/models/runners/testRunState.ts:28](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testRunState.ts#L28)

___

### variables

• `get` **variables**(): [`VariablesContainer`](../wiki/models.variables.variablesContainer.VariablesContainer)

Gets variables

#### Returns

[`VariablesContainer`](../wiki/models.variables.variablesContainer.VariablesContainer)

#### Defined in

[src/models/runners/testRunState.ts:35](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testRunState.ts#L35)

## Methods

### addDriver

▸ **addDriver**(`driver`, `dontSwitchToNewDriver?`): `Promise`<`WebDriver`\>

Adds a new driver, creates proxy, and switches to it

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `driver` | `WebDriver` | `undefined` | Driver to add |
| `dontSwitchToNewDriver` | `boolean` | `false` | If true, will not switch to the added driver |

#### Returns

`Promise`<`WebDriver`\>

The added driver

#### Defined in

[src/models/runners/testRunState.ts:58](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testRunState.ts#L58)

___

### removeAllDrivers

▸ **removeAllDrivers**(): `Promise`<`void`\>

Closes and removes all drivers

#### Returns

`Promise`<`void`\>

#### Defined in

[src/models/runners/testRunState.ts:122](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testRunState.ts#L122)

___

### removeCurrentDriver

▸ **removeCurrentDriver**(): `void`

Removes the current driver

#### Returns

`void`

#### Defined in

[src/models/runners/testRunState.ts:133](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testRunState.ts#L133)

___

### removeDriver

▸ **removeDriver**(`index`): `Promise`<`void`\>

Removes the driver on specified index

**`Throws`**

If index is not correct

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `index` | `number` | Index of driver to remove |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/models/runners/testRunState.ts:106](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testRunState.ts#L106)

___

### switchToDriver

▸ **switchToDriver**(`index`): `WebDriver`

Switches to the driver on specified index

**`Throws`**

If index is not correct

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `index` | `number` | New driver's index |

#### Returns

`WebDriver`

Driver switched to

#### Defined in

[src/models/runners/testRunState.ts:91](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/runners/testRunState.ts#L91)
