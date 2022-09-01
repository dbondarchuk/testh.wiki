# Class: JsEngine

[helpers/js/jsEngine](../wiki/helpers.js.jsEngine).JsEngine

Helper to run JS code

## Table of contents

### Constructors

- [constructor](../wiki/helpers.js.jsEngine.JsEngine#constructor)

### Methods

- [evaluate](../wiki/helpers.js.jsEngine.JsEngine#evaluate)
- [evaluateProperties](../wiki/helpers.js.jsEngine.JsEngine#evaluateproperties)
- [replaceAllAsync](../wiki/helpers.js.jsEngine.JsEngine#replaceallasync)
- [replaceVariables](../wiki/helpers.js.jsEngine.JsEngine#replacevariables)

## Constructors

### constructor

• **new JsEngine**()

## Methods

### evaluate

▸ `Static` **evaluate**(`code`, `context?`): `Promise`<`any`\>

Runs JS code with the context

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `code` | `string` | JS code |
| `context` | `Record`<`string`, `any`\> | Context |

#### Returns

`Promise`<`any`\>

Result of JS code evaluation

#### Defined in

[src/helpers/js/jsEngine.ts:15](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/js/jsEngine.ts#L15)

___

### evaluateProperties

▸ `Static` **evaluateProperties**(`obj`, `variables`, `recursive?`): `Promise`<`any`\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `obj` | `any` | `undefined` |
| `variables` | [`VariablesContainer`](../wiki/models.variables.variablesContainer.VariablesContainer) | `undefined` |
| `recursive` | `boolean` | `true` |

#### Returns

`Promise`<`any`\>

#### Defined in

[src/helpers/js/jsEngine.ts:88](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/js/jsEngine.ts#L88)

___

### replaceAllAsync

▸ `Static` `Private` **replaceAllAsync**(`str`, `regex`, `asyncFn`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |
| `regex` | `RegExp` |
| `asyncFn` | (`match`: `string`, `group`: `string`) => `Promise`<`string`\> |

#### Returns

`Promise`<`string`\>

#### Defined in

[src/helpers/js/jsEngine.ts:30](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/js/jsEngine.ts#L30)

___

### replaceVariables

▸ `Static` **replaceVariables**(`value`, `variables`, `recursive?`): `Promise`<`any`\>

Replaces variables in the expression

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `value` | `string` | `undefined` | Value string |
| `variables` | [`VariablesContainer`](../wiki/models.variables.variablesContainer.VariablesContainer) | `undefined` | Variables to load |
| `recursive` | `boolean` | `true` | - |

#### Returns

`Promise`<`any`\>

Evaluated string

#### Defined in

[src/helpers/js/jsEngine.ts:51](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/helpers/js/jsEngine.ts#L51)
