# Class: Assert

[helpers/assert](../wiki/helpers.assert).Assert

## Table of contents

### Constructors

- [constructor](../wiki/helpers.assert.Assert#constructor)

### Properties

- [ARRAY\_MISMATCH\_TEMPLATE](../wiki/helpers.assert.Assert#array_mismatch_template)
- [ASSERT\_LEFT](../wiki/helpers.assert.Assert#assert_left)
- [ASSERT\_LEFT2](../wiki/helpers.assert.Assert#assert_left2)
- [ASSERT\_LEFT\_INEQUALITY](../wiki/helpers.assert.Assert#assert_left_inequality)
- [ASSERT\_MIDDLE](../wiki/helpers.assert.Assert#assert_middle)
- [ASSERT\_RIGHT](../wiki/helpers.assert.Assert#assert_right)
- [CLOSING\_CHARACTER](../wiki/helpers.assert.Assert#closing_character)
- [OPENING\_CHARACTER](../wiki/helpers.assert.Assert#opening_character)

### Methods

- [assertComparison](../wiki/helpers.assert.Assert#assertcomparison)
- [assertFalse](../wiki/helpers.assert.Assert#assertfalse)
- [assertNumberComparison](../wiki/helpers.assert.Assert#assertnumbercomparison)
- [assertTrue](../wiki/helpers.assert.Assert#asserttrue)
- [fail](../wiki/helpers.assert.Assert#fail)
- [failNotEquals](../wiki/helpers.assert.Assert#failnotequals)
- [format](../wiki/helpers.assert.Assert#format)

## Constructors

### constructor

• **new Assert**()

## Properties

### ARRAY\_MISMATCH\_TEMPLATE

▪ `Static` `Readonly` **ARRAY\_MISMATCH\_TEMPLATE**: ``"arrays differ firstly at element [%d]; expected value is <%s> but was <%s>. %s"``

#### Defined in

[src/helpers/assert.ts:25](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/assert.ts#L25)

___

### ASSERT\_LEFT

▪ `Static` `Readonly` **ASSERT\_LEFT**: `string`

#### Defined in

[src/helpers/assert.ts:16](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/assert.ts#L16)

___

### ASSERT\_LEFT2

▪ `Static` `Readonly` **ASSERT\_LEFT2**: `string`

#### Defined in

[src/helpers/assert.ts:17](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/assert.ts#L17)

___

### ASSERT\_LEFT\_INEQUALITY

▪ `Static` `Readonly` **ASSERT\_LEFT\_INEQUALITY**: `string`

#### Defined in

[src/helpers/assert.ts:22](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/assert.ts#L22)

___

### ASSERT\_MIDDLE

▪ `Static` `Readonly` **ASSERT\_MIDDLE**: `string`

#### Defined in

[src/helpers/assert.ts:19](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/assert.ts#L19)

___

### ASSERT\_RIGHT

▪ `Static` `Readonly` **ASSERT\_RIGHT**: ``"]"``

#### Defined in

[src/helpers/assert.ts:21](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/assert.ts#L21)

___

### CLOSING\_CHARACTER

▪ `Static` `Readonly` **CLOSING\_CHARACTER**: ``"]"``

#### Defined in

[src/helpers/assert.ts:14](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/assert.ts#L14)

___

### OPENING\_CHARACTER

▪ `Static` `Readonly` **OPENING\_CHARACTER**: ``"["``

#### Defined in

[src/helpers/assert.ts:13](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/assert.ts#L13)

## Methods

### assertComparison

▸ `Static` **assertComparison**(`comparison`, `text`, `message?`): `void`

Asserts that a string comparison is ok,
an AssertionException, with the given message, is thrown.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `comparison` | [`StringComparison`](../wiki/models.comparison.stringComparison.StringComparison) | the comparison to evaluate |
| `text` | `string` | target string |
| `message?` | `string` | the assertion error message |

#### Returns

`void`

#### Defined in

[src/helpers/assert.ts:35](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/assert.ts#L35)

___

### assertFalse

▸ `Static` **assertFalse**(`condition`, `message`): `void`

Asserts that a condition is false. If it isn't,
an AssertionException, with the given message, is thrown.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `condition` | `boolean` | the condition to evaluate |
| `message` | `string` | the assertion error message |

#### Returns

`void`

#### Defined in

[src/helpers/assert.ts:185](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/assert.ts#L185)

___

### assertNumberComparison

▸ `Static` **assertNumberComparison**(`comparison`, `value`, `message?`): `void`

Asserts that a number comparison is ok,
an AssertionException, with the given message, is thrown.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `comparison` | [`NumberComparison`](../wiki/models.comparison.numberComparison.NumberComparison) | the comparison to evaluate |
| `value` | `number` | target string |
| `message?` | `string` | the assertion error message |

#### Returns

`void`

#### Defined in

[src/helpers/assert.ts:103](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/assert.ts#L103)

___

### assertTrue

▸ `Static` **assertTrue**(`condition`, `message`): `void`

Asserts that a condition is true. If it isn't,
an AssertionException, with the given message, is thrown.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `condition` | `boolean` | the condition to evaluate |
| `message` | `string` | the assertion error message |

#### Returns

`void`

#### Defined in

[src/helpers/assert.ts:173](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/assert.ts#L173)

___

### fail

▸ `Static` **fail**(`message`, `realCause?`): `void`

Fails a test with the given message and wrapping the original exception.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `message` | `string` | the assertion error message |
| `realCause?` | `Error` | the original exception |

#### Returns

`void`

#### Defined in

[src/helpers/assert.ts:197](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/assert.ts#L197)

___

### failNotEquals

▸ `Static` `Private` **failNotEquals**(`actual`, `expected`, `message?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `actual` | `any` |
| `expected` | `any` |
| `message?` | `string` |

#### Returns

`void`

#### Defined in

[src/helpers/assert.ts:203](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/assert.ts#L203)

___

### format

▸ `Static` `Private` **format**(`actual`, `expected`, `message?`, `equality?`): `string`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `actual` | `any` | `undefined` |
| `expected` | `any` | `undefined` |
| `message?` | `string` | `undefined` |
| `equality` | `boolean` | `false` |

#### Returns

`string`

#### Defined in

[src/helpers/assert.ts:211](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/assert.ts#L211)
