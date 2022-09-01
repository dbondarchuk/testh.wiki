# Class: IComparisson<T, V\>

[models/comparison/iComparison](../wiki/models.comparison.iComparison).IComparisson

Describes comparisson of two objects

## Type parameters

| Name |
| :------ |
| `T` |
| `V` |

## Implemented by

- [`NumberComparison`](../wiki/models.comparison.numberComparison.NumberComparison)
- [`StringComparison`](../wiki/models.comparison.stringComparison.StringComparison)

## Table of contents

### Constructors

- [constructor](../wiki/models.comparison.iComparison.IComparisson#constructor)

### Properties

- [value](../wiki/models.comparison.iComparison.IComparisson#value)

### Methods

- [compare](../wiki/models.comparison.iComparison.IComparisson#compare)

## Constructors

### constructor

• **new IComparisson**<`T`, `V`\>()

#### Type parameters

| Name |
| :------ |
| `T` |
| `V` |

## Properties

### value

• `Abstract` **value**: `T`

Stored value

#### Defined in

[src/models/comparison/iComparison.ts:4](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/comparison/iComparison.ts#L4)

## Methods

### compare

▸ `Abstract` **compare**(`to`): `boolean`

Compares stored value with another value

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `to` | `V` | Value to compare to |

#### Returns

`boolean`

Comparisson result

#### Defined in

[src/models/comparison/iComparison.ts:11](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/comparison/iComparison.ts#L11)
