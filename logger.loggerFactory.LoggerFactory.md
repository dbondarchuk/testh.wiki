# Class: LoggerFactory

[logger/loggerFactory](../wiki/logger.loggerFactory).LoggerFactory

Describes a logger factory

## Implements

- [`ILoggerFactory`](../wiki/models.logger.iLoggerFactory.ILoggerFactory)

## Table of contents

### Constructors

- [constructor](../wiki/logger.loggerFactory.LoggerFactory#constructor)

### Methods

- [get](../wiki/logger.loggerFactory.LoggerFactory#get)

## Constructors

### constructor

• **new LoggerFactory**()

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

#### Implementation of

[ILoggerFactory](../wiki/models.logger.iLoggerFactory.ILoggerFactory).[get](../wiki/models.logger.iLoggerFactory.ILoggerFactory#get)

#### Defined in

[src/logger/loggerFactory.ts:7](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/logger/loggerFactory.ts#L7)
