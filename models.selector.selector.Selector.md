# Class: Selector

[models/selector/selector](../wiki/models.selector.selector).Selector

Describes a selector

## Table of contents

### Constructors

- [constructor](../wiki/models.selector.selector.Selector#constructor)

### Properties

- [relative](../wiki/models.selector.selector.Selector#relative)
- [type](../wiki/models.selector.selector.Selector#type)
- [value](../wiki/models.selector.selector.Selector#value)

### Accessors

- [by](../wiki/models.selector.selector.Selector#by)

### Methods

- [toString](../wiki/models.selector.selector.Selector#tostring)

## Constructors

### constructor

• **new Selector**()

## Properties

### relative

• `Optional` **relative**: [`RelativeSelector`](../wiki/models.selector.relativeSelector.RelativeSelector)[]

#### Defined in

[src/models/selector/selector.ts:22](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/selector/selector.ts#L22)

___

### type

• **type**: `string`

Type of the Selector

#### Defined in

[src/models/selector/selector.ts:14](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/selector/selector.ts#L14)

___

### value

• **value**: `string`

Selector value

#### Defined in

[src/models/selector/selector.ts:19](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/selector/selector.ts#L19)

## Accessors

### by

• `get` **by**(): `By` \| `RelativeBy`

Gets selenium By object

#### Returns

`By` \| `RelativeBy`

#### Defined in

[src/models/selector/selector.ts:27](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/selector/selector.ts#L27)

## Methods

### toString

▸ **toString**(): `string`

#### Returns

`string`

#### Defined in

[src/models/selector/selector.ts:83](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/selector/selector.ts#L83)
