# Class: Test

[models/tests/test](../wiki/models.tests.test).Test

Describes a test

## Table of contents

### Constructors

- [constructor](../wiki/models.tests.test.Test#constructor)

### Properties

- [name](../wiki/models.tests.test.Test#name)
- [pages](../wiki/models.tests.test.Test#pages)
- [steps](../wiki/models.tests.test.Test#steps)
- [variables](../wiki/models.tests.test.Test#variables)

## Constructors

### constructor

• **new Test**()

## Properties

### name

• **name**: `string`

Name of the test

#### Defined in

[src/models/tests/test.ts:12](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/tests/test.ts#L12)

___

### pages

• `Optional` **pages**: [`Page`](../wiki/models.tests.page.Page)[]

Page objects

#### Defined in

[src/models/tests/test.ts:23](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/tests/test.ts#L23)

___

### steps

• **steps**: [`TestSteps`](../wiki/models.tests.testStep.TestSteps)

Steps to run

#### Defined in

[src/models/tests/test.ts:28](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/tests/test.ts#L28)

___

### variables

• `Optional` **variables**: `Record`<`string`, `any`\>

List of predefined variables

#### Defined in

[src/models/tests/test.ts:17](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/tests/test.ts#L17)
