# Class: VariablesContainer

[models/variables/variablesContainer](../wiki/models.variables.variablesContainer).VariablesContainer

Contains variables for the current run

## Table of contents

### Constructors

- [constructor](../wiki/models.variables.variablesContainer.VariablesContainer#constructor)

### Properties

- [\_variables](../wiki/models.variables.variablesContainer.VariablesContainer#_variables)
- [AGENT\_ARCHITECTURE](../wiki/models.variables.variablesContainer.VariablesContainer#agent_architecture)
- [AGENT\_HOST\_NAME](../wiki/models.variables.variablesContainer.VariablesContainer#agent_host_name)
- [AGENT\_IP\_ADDRESS](../wiki/models.variables.variablesContainer.VariablesContainer#agent_ip_address)
- [AGENT\_OS\_NAME](../wiki/models.variables.variablesContainer.VariablesContainer#agent_os_name)
- [AGENT\_OS\_VERSION](../wiki/models.variables.variablesContainer.VariablesContainer#agent_os_version)
- [AGENT\_PREFIX](../wiki/models.variables.variablesContainer.VariablesContainer#agent_prefix)
- [AGENT\_VERSION](../wiki/models.variables.variablesContainer.VariablesContainer#agent_version)
- [API\_LOAD\_TIMES](../wiki/models.variables.variablesContainer.VariablesContainer#api_load_times)
- [API\_PREFIX](../wiki/models.variables.variablesContainer.VariablesContainer#api_prefix)
- [BROWSER\_LAST\_LOAD\_TIME](../wiki/models.variables.variablesContainer.VariablesContainer#browser_last_load_time)
- [BROWSER\_LOAD\_TIMES](../wiki/models.variables.variablesContainer.VariablesContainer#browser_load_times)
- [BROWSER\_PREFIX](../wiki/models.variables.variablesContainer.VariablesContainer#browser_prefix)
- [TASK\_IS\_MONITORING](../wiki/models.variables.variablesContainer.VariablesContainer#task_is_monitoring)
- [TASK\_PREFIX](../wiki/models.variables.variablesContainer.VariablesContainer#task_prefix)
- [TASK\_STEPS\_DONE](../wiki/models.variables.variablesContainer.VariablesContainer#task_steps_done)
- [TASK\_STEP\_NUMBER](../wiki/models.variables.variablesContainer.VariablesContainer#task_step_number)
- [TASK\_TASK\_ID](../wiki/models.variables.variablesContainer.VariablesContainer#task_task_id)
- [TASK\_TEST\_ID](../wiki/models.variables.variablesContainer.VariablesContainer#task_test_id)
- [TASK\_TEST\_NAME](../wiki/models.variables.variablesContainer.VariablesContainer#task_test_name)
- [TASK\_TOTAL\_STEPS](../wiki/models.variables.variablesContainer.VariablesContainer#task_total_steps)

### Accessors

- [variables](../wiki/models.variables.variablesContainer.VariablesContainer#variables)

### Methods

- [\_merge](../wiki/models.variables.variablesContainer.VariablesContainer#_merge)
- [get](../wiki/models.variables.variablesContainer.VariablesContainer#get)
- [initAgentVariables](../wiki/models.variables.variablesContainer.VariablesContainer#initagentvariables)
- [initVariables](../wiki/models.variables.variablesContainer.VariablesContainer#initvariables)
- [merge](../wiki/models.variables.variablesContainer.VariablesContainer#merge)
- [put](../wiki/models.variables.variablesContainer.VariablesContainer#put)
- [fixVariableName](../wiki/models.variables.variablesContainer.VariablesContainer#fixvariablename)
- [getIpAddress](../wiki/models.variables.variablesContainer.VariablesContainer#getipaddress)

## Constructors

### constructor

• **new VariablesContainer**(`variables?`)

Creates new instance of Variables

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `variables?` | [`Variables`](../wiki/models.variables.variables#variables) | Initial variables |

#### Defined in

src/models/variables/variablesContainer.ts:51

## Properties

### \_variables

• `Private` **\_variables**: [`Variables`](../wiki/models.variables.variables#variables) = `{}`

#### Defined in

src/models/variables/variablesContainer.ts:45

___

### AGENT\_ARCHITECTURE

▪ `Static` `Readonly` **AGENT\_ARCHITECTURE**: `string`

#### Defined in

src/models/variables/variablesContainer.ts:34

___

### AGENT\_HOST\_NAME

▪ `Static` `Readonly` **AGENT\_HOST\_NAME**: `string`

#### Defined in

src/models/variables/variablesContainer.ts:30

___

### AGENT\_IP\_ADDRESS

▪ `Static` `Readonly` **AGENT\_IP\_ADDRESS**: `string`

#### Defined in

src/models/variables/variablesContainer.ts:28

___

### AGENT\_OS\_NAME

▪ `Static` `Readonly` **AGENT\_OS\_NAME**: `string`

#### Defined in

src/models/variables/variablesContainer.ts:31

___

### AGENT\_OS\_VERSION

▪ `Static` `Readonly` **AGENT\_OS\_VERSION**: `string`

#### Defined in

src/models/variables/variablesContainer.ts:32

___

### AGENT\_PREFIX

▪ `Static` `Readonly` **AGENT\_PREFIX**: ``"Agent_"``

#### Defined in

src/models/variables/variablesContainer.ts:12

___

### AGENT\_VERSION

▪ `Static` `Readonly` **AGENT\_VERSION**: `string`

#### Defined in

src/models/variables/variablesContainer.ts:36

___

### API\_LOAD\_TIMES

▪ `Static` `Readonly` **API\_LOAD\_TIMES**: `string`

#### Defined in

src/models/variables/variablesContainer.ts:43

___

### API\_PREFIX

▪ `Static` `Readonly` **API\_PREFIX**: ``"Api_"``

#### Defined in

src/models/variables/variablesContainer.ts:15

___

### BROWSER\_LAST\_LOAD\_TIME

▪ `Static` `Readonly` **BROWSER\_LAST\_LOAD\_TIME**: `string`

#### Defined in

src/models/variables/variablesContainer.ts:38

___

### BROWSER\_LOAD\_TIMES

▪ `Static` `Readonly` **BROWSER\_LOAD\_TIMES**: `string`

#### Defined in

src/models/variables/variablesContainer.ts:40

___

### BROWSER\_PREFIX

▪ `Static` `Readonly` **BROWSER\_PREFIX**: ``"Browser_"``

#### Defined in

src/models/variables/variablesContainer.ts:14

___

### TASK\_IS\_MONITORING

▪ `Static` `Readonly` **TASK\_IS\_MONITORING**: `string`

#### Defined in

src/models/variables/variablesContainer.ts:20

___

### TASK\_PREFIX

▪ `Static` `Readonly` **TASK\_PREFIX**: ``"Task_"``

#### Defined in

src/models/variables/variablesContainer.ts:13

___

### TASK\_STEPS\_DONE

▪ `Static` `Readonly` **TASK\_STEPS\_DONE**: `string`

#### Defined in

src/models/variables/variablesContainer.ts:24

___

### TASK\_STEP\_NUMBER

▪ `Static` `Readonly` **TASK\_STEP\_NUMBER**: `string`

#### Defined in

src/models/variables/variablesContainer.ts:22

___

### TASK\_TASK\_ID

▪ `Static` `Readonly` **TASK\_TASK\_ID**: `string`

#### Defined in

src/models/variables/variablesContainer.ts:17

___

### TASK\_TEST\_ID

▪ `Static` `Readonly` **TASK\_TEST\_ID**: `string`

#### Defined in

src/models/variables/variablesContainer.ts:18

___

### TASK\_TEST\_NAME

▪ `Static` `Readonly` **TASK\_TEST\_NAME**: `string`

#### Defined in

src/models/variables/variablesContainer.ts:19

___

### TASK\_TOTAL\_STEPS

▪ `Static` `Readonly` **TASK\_TOTAL\_STEPS**: `string`

#### Defined in

src/models/variables/variablesContainer.ts:25

## Accessors

### variables

• `get` **variables**(): [`Variables`](../wiki/models.variables.variables#variables)

Gets variables

#### Returns

[`Variables`](../wiki/models.variables.variables#variables)

#### Defined in

src/models/variables/variablesContainer.ts:65

## Methods

### \_merge

▸ **_merge**(`baseVariables`): [`VariablesContainer`](../wiki/models.variables.variablesContainer.VariablesContainer)

Creates a new variables with the specified base variables, merged with the current ones

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `baseVariables` | [`Variables`](../wiki/models.variables.variables#variables) | Base variables |

#### Returns

[`VariablesContainer`](../wiki/models.variables.variablesContainer.VariablesContainer)

Merged variables

#### Defined in

src/models/variables/variablesContainer.ts:108

___

### get

▸ **get**(`key`): `any`

Gets a variable by it's name

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `key` | `string` | Variable name |

#### Returns

`any`

Variable value. Undefined if variable doesn't exist

#### Defined in

src/models/variables/variablesContainer.ts:74

___

### initAgentVariables

▸ `Private` **initAgentVariables**(): `void`

#### Returns

`void`

#### Defined in

src/models/variables/variablesContainer.ts:137

___

### initVariables

▸ `Private` **initVariables**(`variables?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `variables?` | [`Variables`](../wiki/models.variables.variables#variables) |

#### Returns

`void`

#### Defined in

src/models/variables/variablesContainer.ts:126

___

### merge

▸ **merge**(`baseVariables`): [`VariablesContainer`](../wiki/models.variables.variablesContainer.VariablesContainer)

Merges with the specified base variables, merged with the current ones

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `baseVariables` | [`Variables`](../wiki/models.variables.variables#variables) | Base variables |

#### Returns

[`VariablesContainer`](../wiki/models.variables.variablesContainer.VariablesContainer)

Merged variables

#### Defined in

src/models/variables/variablesContainer.ts:120

___

### put

▸ **put**(`key`, `value`): `string`

Adds or replaces variable

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `key` | `string` | Variable name |
| `value` | `any` | Variable value |

#### Returns

`string`

Fixed variable name

#### Defined in

src/models/variables/variablesContainer.ts:96

___

### fixVariableName

▸ `Static` `Private` **fixVariableName**(`name`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`string`

#### Defined in

src/models/variables/variablesContainer.ts:55

___

### getIpAddress

▸ `Static` `Private` **getIpAddress**(): `string`

#### Returns

`string`

#### Defined in

src/models/variables/variablesContainer.ts:146
