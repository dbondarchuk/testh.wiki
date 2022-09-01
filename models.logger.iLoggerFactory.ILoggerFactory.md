# Interface: ILoggerFactory

[models/logger/iLoggerFactory](../wiki/models.logger.iLoggerFactory).ILoggerFactory

Describes a logger factory

## Implemented by

- [`LoggerFactory`](../wiki/logger.loggerFactory.LoggerFactory)

## Table of contents

### Methods

- [get](../wiki/models.logger.iLoggerFactory.ILoggerFactory#get)

## Methods

### get

▸ **get**<`T`\>(`type`): [`ILogger`](../wiki/models.logger.iLogger.ILogger)

Gets a new logger for specified type

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | [`Constructor`](../wiki/models.runners.testStepRunnerRegistry#constructor)<`T`\> | Type for the logger |

#### Returns

[`ILogger`](../wiki/models.logger.iLogger.ILogger)

#### Defined in

[src/models/logger/iLoggerFactory.ts:12](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/logger/iLoggerFactory.ts#L12)
