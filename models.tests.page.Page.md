# Class: Page

[models/tests/page](../wiki/models.tests.page).Page

Describes a Page Object model

## Table of contents

### Constructors

- [constructor](../wiki/models.tests.page.Page#constructor)

### Properties

- [\_actions](../wiki/models.tests.page.Page#_actions)
- [displayName](../wiki/models.tests.page.Page#displayname)
- [name](../wiki/models.tests.page.Page#name)
- [variables](../wiki/models.tests.page.Page#variables)

### Accessors

- [actions](../wiki/models.tests.page.Page#actions)

## Constructors

### constructor

• **new Page**()

## Properties

### \_actions

• **\_actions**: `Record`<`string`, [`TestStep`](../wiki/models.tests.testStep.TestStep)[]\>

Map of the page actions (pairs of name and steps to execute).
Exposed to the parsing only

#### Defined in

src/models/tests/page.ts:30

___

### displayName

• **displayName**: `string`

Human friendly display name

#### Defined in

src/models/tests/page.ts:18

___

### name

• **name**: `string`

Unique name to be used in tests

#### Defined in

src/models/tests/page.ts:13

___

### variables

• `Optional` **variables**: [`Variables`](../wiki/models.variables.variables#variables)

List of predefined variables. Will be merged with variables from the test execution. Test's variables will have higher priority.

#### Defined in

src/models/tests/page.ts:23

## Accessors

### actions

• `get` **actions**(): `Record`<`string`, [`TestSteps`](../wiki/models.tests.testStep.TestSteps)\>

Map of the page actions (pairs of name and steps to execute).
Exposed for the actual work

#### Returns

`Record`<`string`, [`TestSteps`](../wiki/models.tests.testStep.TestSteps)\>

#### Defined in

src/models/tests/page.ts:36
