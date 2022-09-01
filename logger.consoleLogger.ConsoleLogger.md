# Class: ConsoleLogger

[logger/consoleLogger](../wiki/logger.consoleLogger).ConsoleLogger

Describes a logger

## Implements

- [`ILogger`](../wiki/models.logger.iLogger.ILogger)

## Table of contents

### Constructors

- [constructor](../wiki/logger.consoleLogger.ConsoleLogger#constructor)

### Methods

- [error](../wiki/logger.consoleLogger.ConsoleLogger#error)
- [format](../wiki/logger.consoleLogger.ConsoleLogger#format)
- [info](../wiki/logger.consoleLogger.ConsoleLogger#info)
- [warning](../wiki/logger.consoleLogger.ConsoleLogger#warning)

## Constructors

### constructor

• **new ConsoleLogger**(`typeName`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `typeName` | `string` |

#### Defined in

[src/logger/consoleLogger.ts:5](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/logger/consoleLogger.ts#L5)

## Methods

### error

▸ **error**(`message`): `void`

Writes an error message

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `message` | `string` | Message |

#### Returns

`void`

#### Implementation of

[ILogger](../wiki/models.logger.iLogger.ILogger).[error](../wiki/models.logger.iLogger.ILogger#error)

#### Defined in

[src/logger/consoleLogger.ts:15](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/logger/consoleLogger.ts#L15)

___

### format

▸ `Private` **format**(`message`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |

#### Returns

`string`

#### Defined in

[src/logger/consoleLogger.ts:19](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/logger/consoleLogger.ts#L19)

___

### info

▸ **info**(`message`): `void`

Writes an informational message

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `message` | `string` | Message |

#### Returns

`void`

#### Implementation of

[ILogger](../wiki/models.logger.iLogger.ILogger).[info](../wiki/models.logger.iLogger.ILogger#info)

#### Defined in

[src/logger/consoleLogger.ts:7](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/logger/consoleLogger.ts#L7)

___

### warning

▸ **warning**(`message`): `void`

Writes a warning message

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `message` | `string` | Message |

#### Returns

`void`

#### Implementation of

[ILogger](../wiki/models.logger.iLogger.ILogger).[warning](../wiki/models.logger.iLogger.ILogger#warning)

#### Defined in

[src/logger/consoleLogger.ts:11](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/logger/consoleLogger.ts#L11)
