# Class: PropertyIsRequiredException

[models/exceptions/propertyIsRequiredException](../wiki/models.exceptions.propertyIsRequiredException).PropertyIsRequiredException

Describes an error on missed property

## Hierarchy

- `Error`

  ↳ **`PropertyIsRequiredException`**

## Table of contents

### Constructors

- [constructor](../wiki/models.exceptions.propertyIsRequiredException.PropertyIsRequiredException#constructor)

### Properties

- [cause](../wiki/models.exceptions.propertyIsRequiredException.PropertyIsRequiredException#cause)
- [message](../wiki/models.exceptions.propertyIsRequiredException.PropertyIsRequiredException#message)
- [name](../wiki/models.exceptions.propertyIsRequiredException.PropertyIsRequiredException#name)
- [stack](../wiki/models.exceptions.propertyIsRequiredException.PropertyIsRequiredException#stack)
- [prepareStackTrace](../wiki/models.exceptions.propertyIsRequiredException.PropertyIsRequiredException#preparestacktrace)
- [stackTraceLimit](../wiki/models.exceptions.propertyIsRequiredException.PropertyIsRequiredException#stacktracelimit)

### Methods

- [captureStackTrace](../wiki/models.exceptions.propertyIsRequiredException.PropertyIsRequiredException#capturestacktrace)

## Constructors

### constructor

• **new PropertyIsRequiredException**(`propertyName`)

Creates a new instance

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `propertyName` | `string` | Name of the property |

#### Overrides

Error.constructor

#### Defined in

[src/models/exceptions/propertyIsRequiredException.ts:9](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/exceptions/propertyIsRequiredException.ts#L9)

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
