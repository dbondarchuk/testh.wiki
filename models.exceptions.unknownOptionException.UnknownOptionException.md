# Class: UnknownOptionException

[models/exceptions/unknownOptionException](../wiki/models.exceptions.unknownOptionException).UnknownOptionException

Describes an error happening on unknow option

## Hierarchy

- `Error`

  ↳ **`UnknownOptionException`**

## Table of contents

### Constructors

- [constructor](../wiki/models.exceptions.unknownOptionException.UnknownOptionException#constructor)

### Properties

- [cause](../wiki/models.exceptions.unknownOptionException.UnknownOptionException#cause)
- [message](../wiki/models.exceptions.unknownOptionException.UnknownOptionException#message)
- [name](../wiki/models.exceptions.unknownOptionException.UnknownOptionException#name)
- [stack](../wiki/models.exceptions.unknownOptionException.UnknownOptionException#stack)
- [prepareStackTrace](../wiki/models.exceptions.unknownOptionException.UnknownOptionException#preparestacktrace)
- [stackTraceLimit](../wiki/models.exceptions.unknownOptionException.UnknownOptionException#stacktracelimit)

### Methods

- [captureStackTrace](../wiki/models.exceptions.unknownOptionException.UnknownOptionException#capturestacktrace)

## Constructors

### constructor

• **new UnknownOptionException**(`message?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `message?` | `string` |

#### Inherited from

Error.constructor

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1054

• **new UnknownOptionException**(`message?`, `options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `message?` | `string` |
| `options?` | `ErrorOptions` |

#### Inherited from

Error.constructor

#### Defined in

node_modules/typescript/lib/lib.es2022.error.d.ts:30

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
