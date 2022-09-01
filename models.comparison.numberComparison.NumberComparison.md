# Class: NumberComparison

[models/comparison/numberComparison](../wiki/models.comparison.numberComparison).NumberComparison

Describes a comparisson of the strings

## Implements

- [`IComparisson`](../wiki/models.comparison.iComparison.IComparisson)<`number`, `number`\>

## Table of contents

### Constructors

- [constructor](../wiki/models.comparison.numberComparison.NumberComparison#constructor)

### Properties

- [type](../wiki/models.comparison.numberComparison.NumberComparison#type)
- [value](../wiki/models.comparison.numberComparison.NumberComparison#value)

### Methods

- [compare](../wiki/models.comparison.numberComparison.NumberComparison#compare)
- [toString](../wiki/models.comparison.numberComparison.NumberComparison#tostring)

## Constructors

### constructor

• **new NumberComparison**()

## Properties

### type

• **type**: `string`

Comparisson type

#### Defined in

[src/models/comparison/numberComparison.ts:14](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/comparison/numberComparison.ts#L14)

___

### value

• **value**: `number`

Value to compare to

#### Implementation of

[IComparisson](../wiki/models.comparison.iComparison.IComparisson).[value](../wiki/models.comparison.iComparison.IComparisson#value)

#### Defined in

[src/models/comparison/numberComparison.ts:17](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/comparison/numberComparison.ts#L17)

## Methods

### compare

▸ **compare**(`to`): `boolean`

Compares two values

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `to` | `number` | Another value |

#### Returns

`boolean`

True if two number satisfy condition

#### Implementation of

[IComparisson](../wiki/models.comparison.iComparison.IComparisson).[compare](../wiki/models.comparison.iComparison.IComparisson#compare)

#### Defined in

[src/models/comparison/numberComparison.ts:24](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/comparison/numberComparison.ts#L24)

___

### toString

▸ **toString**(): `string`

#### Returns

`string`

#### Defined in

[src/models/comparison/numberComparison.ts:62](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/comparison/numberComparison.ts#L62)
