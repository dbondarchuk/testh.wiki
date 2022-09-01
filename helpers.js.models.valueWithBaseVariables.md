# Module: helpers/js/models/valueWithBaseVariables

## Table of contents

### Classes

- [WrapperWithVariables](../wiki/helpers.js.models.valueWithBaseVariables.WrapperWithVariables)

### Functions

- [IsObject](../wiki/helpers.js.models.valueWithBaseVariables#isobject)
- [WithVariables](../wiki/helpers.js.models.valueWithBaseVariables#withvariables)
- [getVariables](../wiki/helpers.js.models.valueWithBaseVariables#getvariables)
- [hasVariables](../wiki/helpers.js.models.valueWithBaseVariables#hasvariables)
- [setVariables](../wiki/helpers.js.models.valueWithBaseVariables#setvariables)

## Functions

### IsObject

▸ **IsObject**(`x`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `any` |

#### Returns

`boolean`

#### Defined in

src/helpers/js/models/valueWithBaseVariables.ts:48

___

### WithVariables

▸ **WithVariables**(`variables`): (`target`: `any`, `propertyKey`: `string` \| `symbol`) => `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `variables` | [`Variables`](../wiki/models.variables.variables#variables) |

#### Returns

`fn`

▸ (`target`, `propertyKey`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `any` |
| `propertyKey` | `string` \| `symbol` |

##### Returns

`void`

#### Defined in

src/helpers/js/models/valueWithBaseVariables.ts:30

___

### getVariables

▸ **getVariables**(`target`): [`Variables`](../wiki/models.variables.variables#variables)

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `any` |

#### Returns

[`Variables`](../wiki/models.variables.variables#variables)

#### Defined in

src/helpers/js/models/valueWithBaseVariables.ts:44

___

### hasVariables

▸ **hasVariables**(`target`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `any` |

#### Returns

`boolean`

#### Defined in

src/helpers/js/models/valueWithBaseVariables.ts:40

___

### setVariables

▸ **setVariables**<`T`\>(`target`, `variables`): `T`

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `T` |
| `variables` | [`Variables`](../wiki/models.variables.variables#variables) |

#### Returns

`T`

#### Defined in

src/helpers/js/models/valueWithBaseVariables.ts:35
