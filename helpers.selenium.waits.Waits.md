# Class: Waits

[helpers/selenium/waits](../wiki/helpers.selenium.waits).Waits

Contains list of methods to work with waits

## Table of contents

### Constructors

- [constructor](../wiki/helpers.selenium.waits.Waits#constructor)

### Methods

- [untilNotPresent](../wiki/helpers.selenium.waits.Waits#untilnotpresent)

## Constructors

### constructor

• **new Waits**()

## Methods

### untilNotPresent

▸ `Static` **untilNotPresent**(`locator`): (`driver`: `WebDriver`) => `Promise`<`boolean`\>

Creates a condition to wait for element not to be present in the document

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `locator` | `Locator` | Element locator |

#### Returns

`fn`

Fn for WebDriver.wait

▸ (`driver`): `Promise`<`boolean`\>

Creates a condition to wait for element not to be present in the document

##### Parameters

| Name | Type |
| :------ | :------ |
| `driver` | `WebDriver` |

##### Returns

`Promise`<`boolean`\>

Fn for WebDriver.wait

#### Defined in

[src/helpers/selenium/waits.ts:12](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/selenium/waits.ts#L12)
