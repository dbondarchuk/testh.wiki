# Interface: ILogger

[models/logger/iLogger](../wiki/models.logger.iLogger).ILogger

Describes a logger

## Implemented by

- [`ConsoleLogger`](../wiki/logger.consoleLogger.ConsoleLogger)

## Table of contents

### Methods

- [error](../wiki/models.logger.iLogger.ILogger#error)
- [info](../wiki/models.logger.iLogger.ILogger#info)
- [warning](../wiki/models.logger.iLogger.ILogger#warning)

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

#### Defined in

[src/models/logger/iLogger.ts:20](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/logger/iLogger.ts#L20)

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

#### Defined in

[src/models/logger/iLogger.ts:9](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/logger/iLogger.ts#L9)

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

#### Defined in

[src/models/logger/iLogger.ts:14](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/logger/iLogger.ts#L14)
