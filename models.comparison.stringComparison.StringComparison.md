# Class: StringComparison

[models/comparison/stringComparison](../wiki/models.comparison.stringComparison).StringComparison

Describes a comparisson of the strings

## Implements

- [`IComparisson`](../wiki/models.comparison.iComparison.IComparisson)<`string`, `string`\>

## Table of contents

### Constructors

- [constructor](../wiki/models.comparison.stringComparison.StringComparison#constructor)

### Properties

- [ignoreCase](../wiki/models.comparison.stringComparison.StringComparison#ignorecase)
- [type](../wiki/models.comparison.stringComparison.StringComparison#type)
- [value](../wiki/models.comparison.stringComparison.StringComparison#value)

### Methods

- [compare](../wiki/models.comparison.stringComparison.StringComparison#compare)
- [toString](../wiki/models.comparison.stringComparison.StringComparison#tostring)

## Constructors

### constructor

• **new StringComparison**()

## Properties

### ignoreCase

• `Optional` **ignoreCase**: `boolean`

Should the case be ignored

#### Defined in

[src/models/comparison/stringComparison.ts:25](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/comparison/stringComparison.ts#L25)

___

### type

• **type**: `string`

Comparisson type

#### Defined in

[src/models/comparison/stringComparison.ts:19](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/comparison/stringComparison.ts#L19)

___

### value

• **value**: `string`

Value to compare to

#### Implementation of

[IComparisson](../wiki/models.comparison.iComparison.IComparisson).[value](../wiki/models.comparison.iComparison.IComparisson#value)

#### Defined in

[src/models/comparison/stringComparison.ts:22](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/comparison/stringComparison.ts#L22)

## Methods

### compare

▸ **compare**(`to`): `boolean`

Compares two values

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `to` | `string` | Another value |

#### Returns

`boolean`

True if two strings are equal

#### Implementation of

[IComparisson](../wiki/models.comparison.iComparison.IComparisson).[compare](../wiki/models.comparison.iComparison.IComparisson#compare)

#### Defined in

[src/models/comparison/stringComparison.ts:32](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/comparison/stringComparison.ts#L32)

___

### toString

▸ **toString**(): `string`

#### Returns

`string`

#### Defined in

[src/models/comparison/stringComparison.ts:67](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/comparison/stringComparison.ts#L67)
