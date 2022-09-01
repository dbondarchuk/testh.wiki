# Class: AssertionException

[models/exceptions/assertionException](../wiki/models.exceptions.assertionException).AssertionException

Describes an error which happens on failed assertion

## Hierarchy

- `Error`

  ↳ **`AssertionException`**

## Table of contents

### Constructors

- [constructor](../wiki/models.exceptions.assertionException.AssertionException#constructor)

### Properties

- [cause](../wiki/models.exceptions.assertionException.AssertionException#cause)
- [message](../wiki/models.exceptions.assertionException.AssertionException#message)
- [name](../wiki/models.exceptions.assertionException.AssertionException#name)
- [stack](../wiki/models.exceptions.assertionException.AssertionException#stack)
- [prepareStackTrace](../wiki/models.exceptions.assertionException.AssertionException#preparestacktrace)
- [stackTraceLimit](../wiki/models.exceptions.assertionException.AssertionException#stacktracelimit)

### Accessors

- [initialError](../wiki/models.exceptions.assertionException.AssertionException#initialerror)

### Methods

- [captureStackTrace](../wiki/models.exceptions.assertionException.AssertionException#capturestacktrace)

## Constructors

### constructor

• **new AssertionException**(`message`, `_initialError?`)

Creates new instance

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `message` | `string` | Error message |
| `_initialError?` | `Error` | Initial cause of the error |

#### Overrides

Error.constructor

#### Defined in

[src/models/exceptions/assertionException.ts:8](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/exceptions/assertionException.ts#L8)

## Properties

### cause

• `Optional` **cause**: `unknown`

#### Inherited from

Error.cause

#### Defined in

node_modules/typescript/lib/lib.es2022.error.d.ts:26

___

### message

• **message**: `string`

#### Inherited from

Error.message

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1049

___

### name

• **name**: `string`

#### Inherited from

Error.name

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1048

___

### stack

• `Optional` **stack**: `string`

#### Inherited from

Error.stack

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1050

___

### prepareStackTrace

▪ `Static` `Optional` **prepareStackTrace**: (`err`: `Error`, `stackTraces`: `CallSite`[]) => `any`

#### Type declaration

▸ (`err`, `stackTraces`): `any`

Optional override for formatting stack traces

**`See`**

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

##### Parameters

| Name | Type |
| :------ | :------ |
| `err` | `Error` |
| `stackTraces` | `CallSite`[] |

##### Returns

`any`

#### Inherited from

Error.prepareStackTrace

#### Defined in

node_modules/@types/node/globals.d.ts:11

___

### stackTraceLimit

▪ `Static` **stackTraceLimit**: `number`

#### Inherited from

Error.stackTraceLimit

#### Defined in

node_modules/@types/node/globals.d.ts:13

## Accessors

### initialError

• `get` **initialError**(): `Error`

Initial cause of the error

#### Returns

`Error`

#### Defined in

[src/models/exceptions/assertionException.ts:15](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/exceptions/assertionException.ts#L15)

## Methods

### captureStackTrace

▸ `Static` **captureStackTrace**(`targetObject`, `constructorOpt?`): `void`

Create .stack property on a target object

#### Parameters

| Name | Type |
| :------ | :------ |
| `targetObject` | `object` |
| `constructorOpt?` | `Function` |

#### Returns

`void`

#### Inherited from

Error.captureStackTrace

#### Defined in

node_modules/@types/node/globals.d.ts:4
