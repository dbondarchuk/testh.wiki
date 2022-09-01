# Class: ElementNotFoundException

[models/exceptions/elementNotFoundException](../wiki/models.exceptions.elementNotFoundException).ElementNotFoundException

Describes an error on not found element

## Hierarchy

- `Error`

  ↳ **`ElementNotFoundException`**

## Table of contents

### Constructors

- [constructor](../wiki/models.exceptions.elementNotFoundException.ElementNotFoundException#constructor)

### Properties

- [cause](../wiki/models.exceptions.elementNotFoundException.ElementNotFoundException#cause)
- [message](../wiki/models.exceptions.elementNotFoundException.ElementNotFoundException#message)
- [name](../wiki/models.exceptions.elementNotFoundException.ElementNotFoundException#name)
- [stack](../wiki/models.exceptions.elementNotFoundException.ElementNotFoundException#stack)
- [prepareStackTrace](../wiki/models.exceptions.elementNotFoundException.ElementNotFoundException#preparestacktrace)
- [stackTraceLimit](../wiki/models.exceptions.elementNotFoundException.ElementNotFoundException#stacktracelimit)

### Methods

- [captureStackTrace](../wiki/models.exceptions.elementNotFoundException.ElementNotFoundException#capturestacktrace)

## Constructors

### constructor

• **new ElementNotFoundException**(`selector`)

Creates a new instance

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `selector` | [`Selector`](../wiki/models.selector.selector.Selector) | Element selector |

#### Overrides

Error.constructor

#### Defined in

[src/models/exceptions/elementNotFoundException.ts:11](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/exceptions/elementNotFoundException.ts#L11)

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
