# Interface: TestStep

[models/tests/testStep](../wiki/models.tests.testStep).TestStep

Describes a test step value

## Table of contents

### Properties

- [condition](../wiki/models.tests.testStep.TestStep#condition)
- [disabled](../wiki/models.tests.testStep.TestStep#disabled)
- [ignoreError](../wiki/models.tests.testStep.TestStep#ignoreerror)
- [name](../wiki/models.tests.testStep.TestStep#name)
- [runOnFailure](../wiki/models.tests.testStep.TestStep#runonfailure)
- [type](../wiki/models.tests.testStep.TestStep#type)
- [values](../wiki/models.tests.testStep.TestStep#values)

## Properties

### condition

• `Optional` **condition**: `string`

Boolean JS condition to determine if step should be run

#### Defined in

[src/models/tests/testStep.ts:32](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/tests/testStep.ts#L32)

___

### disabled

• `Optional` **disabled**: `boolean`

Is this test step disabled

#### Defined in

[src/models/tests/testStep.ts:17](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/tests/testStep.ts#L17)

___

### ignoreError

• `Optional` **ignoreError**: `boolean`

Should error produced by this step ignored

#### Defined in

[src/models/tests/testStep.ts:27](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/tests/testStep.ts#L27)

___

### name

• **name**: `string`

Name of this step

#### Defined in

[src/models/tests/testStep.ts:37](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/tests/testStep.ts#L37)

___

### runOnFailure

• `Optional` **runOnFailure**: `boolean`

Should this step run even when test is already failed

#### Defined in

[src/models/tests/testStep.ts:22](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/tests/testStep.ts#L22)

___

### type

• **type**: `string`

Type of the test

#### Defined in

[src/models/tests/testStep.ts:12](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/tests/testStep.ts#L12)

___

### values

• **values**: `Record`<`string`, `any`\>

Values of the step properties

#### Defined in

[src/models/tests/testStep.ts:42](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/tests/testStep.ts#L42)
