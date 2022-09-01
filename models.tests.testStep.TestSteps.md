# Class: TestSteps

[models/tests/testStep](../wiki/models.tests.testStep).TestSteps

Describes a list of tests steps with additional variables for those steps

## Hierarchy

- `Array`<[`TestStep`](../wiki/models.tests.testStep.TestStep)\>

  ↳ **`TestSteps`**

## Table of contents

### Constructors

- [constructor](../wiki/models.tests.testStep.TestSteps#constructor)

### Properties

- [length](../wiki/models.tests.testStep.TestSteps#length)
- [variables](../wiki/models.tests.testStep.TestSteps#variables)
- [[species]](../wiki/models.tests.testStep.TestSteps#%5Bspecies%5D)

### Methods

- [[iterator]](../wiki/models.tests.testStep.TestSteps#%5Biterator%5D)
- [[unscopables]](../wiki/models.tests.testStep.TestSteps#%5Bunscopables%5D)
- [at](../wiki/models.tests.testStep.TestSteps#at)
- [concat](../wiki/models.tests.testStep.TestSteps#concat)
- [copyWithin](../wiki/models.tests.testStep.TestSteps#copywithin)
- [entries](../wiki/models.tests.testStep.TestSteps#entries)
- [every](../wiki/models.tests.testStep.TestSteps#every)
- [fill](../wiki/models.tests.testStep.TestSteps#fill)
- [filter](../wiki/models.tests.testStep.TestSteps#filter)
- [find](../wiki/models.tests.testStep.TestSteps#find)
- [findIndex](../wiki/models.tests.testStep.TestSteps#findindex)
- [flat](../wiki/models.tests.testStep.TestSteps#flat)
- [flatMap](../wiki/models.tests.testStep.TestSteps#flatmap)
- [forEach](../wiki/models.tests.testStep.TestSteps#foreach)
- [includes](../wiki/models.tests.testStep.TestSteps#includes)
- [indexOf](../wiki/models.tests.testStep.TestSteps#indexof)
- [join](../wiki/models.tests.testStep.TestSteps#join)
- [keys](../wiki/models.tests.testStep.TestSteps#keys)
- [lastIndexOf](../wiki/models.tests.testStep.TestSteps#lastindexof)
- [map](../wiki/models.tests.testStep.TestSteps#map)
- [pop](../wiki/models.tests.testStep.TestSteps#pop)
- [push](../wiki/models.tests.testStep.TestSteps#push)
- [reduce](../wiki/models.tests.testStep.TestSteps#reduce)
- [reduceRight](../wiki/models.tests.testStep.TestSteps#reduceright)
- [reverse](../wiki/models.tests.testStep.TestSteps#reverse)
- [shift](../wiki/models.tests.testStep.TestSteps#shift)
- [slice](../wiki/models.tests.testStep.TestSteps#slice)
- [some](../wiki/models.tests.testStep.TestSteps#some)
- [sort](../wiki/models.tests.testStep.TestSteps#sort)
- [splice](../wiki/models.tests.testStep.TestSteps#splice)
- [toLocaleString](../wiki/models.tests.testStep.TestSteps#tolocalestring)
- [toString](../wiki/models.tests.testStep.TestSteps#tostring)
- [unshift](../wiki/models.tests.testStep.TestSteps#unshift)
- [values](../wiki/models.tests.testStep.TestSteps#values)
- [from](../wiki/models.tests.testStep.TestSteps#from)
- [isArray](../wiki/models.tests.testStep.TestSteps#isarray)
- [of](../wiki/models.tests.testStep.TestSteps#of)

## Constructors

### constructor

• **new TestSteps**(`arrayLength`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `arrayLength` | `number` |

#### Inherited from

Array<TestStep\>.constructor

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1481

• **new TestSteps**(...`items`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...items` | [`TestStep`](../wiki/models.tests.testStep.TestStep)[] |

#### Inherited from

Array<TestStep\>.constructor

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1482

## Properties

### length

• **length**: `number`

Gets or sets the length of the array. This is a number one higher than the highest index in the array.

#### Inherited from

Array.length

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1299

___

### variables

• **variables**: [`Variables`](../wiki/models.variables.variables#variables)

Additional base variables for the steps

#### Defined in

[src/models/tests/testStep.ts:188](https://github.com/dbondarchuk/testh/blob/4a3e84b/src/models/tests/testStep.ts#L188)

___

### [species]

▪ `Static` `Readonly` **[species]**: `ArrayConstructor`

#### Inherited from

Array.\_\_@species@601

#### Defined in

node_modules/typescript/lib/lib.es2015.symbol.wellknown.d.ts:314

## Methods

### [iterator]

▸ **[iterator]**(): `IterableIterator`<[`TestStep`](../wiki/models.tests.testStep.TestStep)\>

Iterator

#### Returns

`IterableIterator`<[`TestStep`](../wiki/models.tests.testStep.TestStep)\>

#### Inherited from

Array.\_\_@iterator@83

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:60

___

### [unscopables]

▸ **[unscopables]**(): `Object`

Returns an object whose properties have the value 'true'
when they will be absent when used in a 'with' statement.

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `copyWithin` | `boolean` |
| `entries` | `boolean` |
| `fill` | `boolean` |
| `find` | `boolean` |
| `findIndex` | `boolean` |
| `keys` | `boolean` |
| `values` | `boolean` |

#### Inherited from

Array.\_\_@unscopables@85

#### Defined in

node_modules/typescript/lib/lib.es2015.symbol.wellknown.d.ts:99

___

### at

▸ **at**(`index`): [`TestStep`](../wiki/models.tests.testStep.TestStep)

Returns the item located at the specified index.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `index` | `number` | The zero-based index of the desired code unit. A negative index will count back from the last item. |

#### Returns

[`TestStep`](../wiki/models.tests.testStep.TestStep)

#### Inherited from

Array.at

#### Defined in

node_modules/typescript/lib/lib.es2022.array.d.ts:26

___

### concat

▸ **concat**(...`items`): [`TestStep`](../wiki/models.tests.testStep.TestStep)[]

Combines two or more arrays.
This method returns a new array without modifying any existing arrays.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...items` | `ConcatArray`<[`TestStep`](../wiki/models.tests.testStep.TestStep)\>[] | Additional arrays and/or items to add to the end of the array. |

#### Returns

[`TestStep`](../wiki/models.tests.testStep.TestStep)[]

#### Inherited from

Array.concat

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1323

▸ **concat**(...`items`): [`TestStep`](../wiki/models.tests.testStep.TestStep)[]

Combines two or more arrays.
This method returns a new array without modifying any existing arrays.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...items` | ([`TestStep`](../wiki/models.tests.testStep.TestStep) \| `ConcatArray`<[`TestStep`](../wiki/models.tests.testStep.TestStep)\>)[] | Additional arrays and/or items to add to the end of the array. |

#### Returns

[`TestStep`](../wiki/models.tests.testStep.TestStep)[]

#### Inherited from

Array.concat

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1329

___

### copyWithin

▸ **copyWithin**(`target`, `start`, `end?`): [`TestSteps`](../wiki/models.tests.testStep.TestSteps)

Returns the this object after copying a section of the array identified by start and end
to the same array starting at position target

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `target` | `number` | If target is negative, it is treated as length+target where length is the  length of the array. |
| `start` | `number` | If start is negative, it is treated as length+start. If end is negative, it  is treated as length+end. |
| `end?` | `number` | If not specified, length of the this object is used as its default value. |

#### Returns

[`TestSteps`](../wiki/models.tests.testStep.TestSteps)

#### Inherited from

Array.copyWithin

#### Defined in

node_modules/typescript/lib/lib.es2015.core.d.ts:64

___

### entries

▸ **entries**(): `IterableIterator`<[`number`, [`TestStep`](../wiki/models.tests.testStep.TestStep)]\>

Returns an iterable of key, value pairs for every entry in the array

#### Returns

`IterableIterator`<[`number`, [`TestStep`](../wiki/models.tests.testStep.TestStep)]\>

#### Inherited from

Array.entries

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:65

___

### every

▸ **every**<`S`\>(`predicate`, `thisArg?`): this is S[]

Determines whether all the members of an array satisfy the specified test.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TestStep`](../wiki/models.tests.testStep.TestStep) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `predicate` | (`value`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `index`: `number`, `array`: [`TestStep`](../wiki/models.tests.testStep.TestStep)[]) => value is S | A function that accepts up to three arguments. The every method calls  the predicate function for each element in the array until the predicate returns a value  which is coercible to the Boolean value false, or until the end of the array. |
| `thisArg?` | `any` | An object to which the this keyword can refer in the predicate function.  If thisArg is omitted, undefined is used as the this value. |

#### Returns

this is S[]

#### Inherited from

Array.every

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1406

▸ **every**(`predicate`, `thisArg?`): `boolean`

Determines whether all the members of an array satisfy the specified test.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `predicate` | (`value`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `index`: `number`, `array`: [`TestStep`](../wiki/models.tests.testStep.TestStep)[]) => `unknown` | A function that accepts up to three arguments. The every method calls  the predicate function for each element in the array until the predicate returns a value  which is coercible to the Boolean value false, or until the end of the array. |
| `thisArg?` | `any` | An object to which the this keyword can refer in the predicate function.  If thisArg is omitted, undefined is used as the this value. |

#### Returns

`boolean`

#### Inherited from

Array.every

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1415

___

### fill

▸ **fill**(`value`, `start?`, `end?`): [`TestSteps`](../wiki/models.tests.testStep.TestSteps)

Changes all array elements from `start` to `end` index to a static `value` and returns the modified array

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | [`TestStep`](../wiki/models.tests.testStep.TestStep) | value to fill array section with |
| `start?` | `number` | index to start filling the array at. If start is negative, it is treated as  length+start where length is the length of the array. |
| `end?` | `number` | index to stop filling the array at. If end is negative, it is treated as  length+end. |

#### Returns

[`TestSteps`](../wiki/models.tests.testStep.TestSteps)

#### Inherited from

Array.fill

#### Defined in

node_modules/typescript/lib/lib.es2015.core.d.ts:53

___

### filter

▸ **filter**<`S`\>(`predicate`, `thisArg?`): `S`[]

Returns the elements of an array that meet the condition specified in a callback function.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TestStep`](../wiki/models.tests.testStep.TestStep) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `predicate` | (`value`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `index`: `number`, `array`: [`TestStep`](../wiki/models.tests.testStep.TestStep)[]) => value is S | A function that accepts up to three arguments. The filter method calls the predicate function one time for each element in the array. |
| `thisArg?` | `any` | An object to which the this keyword can refer in the predicate function. If thisArg is omitted, undefined is used as the this value. |

#### Returns

`S`[]

#### Inherited from

Array.filter

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1442

▸ **filter**(`predicate`, `thisArg?`): [`TestStep`](../wiki/models.tests.testStep.TestStep)[]

Returns the elements of an array that meet the condition specified in a callback function.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `predicate` | (`value`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `index`: `number`, `array`: [`TestStep`](../wiki/models.tests.testStep.TestStep)[]) => `unknown` | A function that accepts up to three arguments. The filter method calls the predicate function one time for each element in the array. |
| `thisArg?` | `any` | An object to which the this keyword can refer in the predicate function. If thisArg is omitted, undefined is used as the this value. |

#### Returns

[`TestStep`](../wiki/models.tests.testStep.TestStep)[]

#### Inherited from

Array.filter

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1448

___

### find

▸ **find**<`S`\>(`predicate`, `thisArg?`): `S`

Returns the value of the first element in the array where predicate is true, and undefined
otherwise.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TestStep`](../wiki/models.tests.testStep.TestStep) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `predicate` | (`this`: `void`, `value`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `index`: `number`, `obj`: [`TestStep`](../wiki/models.tests.testStep.TestStep)[]) => value is S | find calls predicate once for each element of the array, in ascending  order, until it finds one where predicate returns true. If such an element is found, find  immediately returns that element value. Otherwise, find returns undefined. |
| `thisArg?` | `any` | If provided, it will be used as the this value for each invocation of  predicate. If it is not provided, undefined is used instead. |

#### Returns

`S`

#### Inherited from

Array.find

#### Defined in

node_modules/typescript/lib/lib.es2015.core.d.ts:31

▸ **find**(`predicate`, `thisArg?`): [`TestStep`](../wiki/models.tests.testStep.TestStep)

#### Parameters

| Name | Type |
| :------ | :------ |
| `predicate` | (`value`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `index`: `number`, `obj`: [`TestStep`](../wiki/models.tests.testStep.TestStep)[]) => `unknown` |
| `thisArg?` | `any` |

#### Returns

[`TestStep`](../wiki/models.tests.testStep.TestStep)

#### Inherited from

Array.find

#### Defined in

node_modules/typescript/lib/lib.es2015.core.d.ts:32

___

### findIndex

▸ **findIndex**(`predicate`, `thisArg?`): `number`

Returns the index of the first element in the array where predicate is true, and -1
otherwise.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `predicate` | (`value`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `index`: `number`, `obj`: [`TestStep`](../wiki/models.tests.testStep.TestStep)[]) => `unknown` | find calls predicate once for each element of the array, in ascending  order, until it finds one where predicate returns true. If such an element is found,  findIndex immediately returns that element index. Otherwise, findIndex returns -1. |
| `thisArg?` | `any` | If provided, it will be used as the this value for each invocation of  predicate. If it is not provided, undefined is used instead. |

#### Returns

`number`

#### Inherited from

Array.findIndex

#### Defined in

node_modules/typescript/lib/lib.es2015.core.d.ts:43

___

### flat

▸ **flat**<`A`, `D`\>(`this`, `depth?`): `FlatArray`<`A`, `D`\>[]

Returns a new array with all sub-array elements concatenated into it recursively up to the
specified depth.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | `A` |
| `D` | extends `number` = ``1`` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `A` | - |
| `depth?` | `D` | The maximum recursion depth |

#### Returns

`FlatArray`<`A`, `D`\>[]

#### Inherited from

Array.flat

#### Defined in

node_modules/typescript/lib/lib.es2019.array.d.ts:81

___

### flatMap

▸ **flatMap**<`U`, `This`\>(`callback`, `thisArg?`): `U`[]

Calls a defined callback function on each element of an array. Then, flattens the result into
a new array.
This is identical to a map followed by flat with depth 1.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `U` | `U` |
| `This` | `undefined` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callback` | (`this`: `This`, `value`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `index`: `number`, `array`: [`TestStep`](../wiki/models.tests.testStep.TestStep)[]) => `U` \| readonly `U`[] | A function that accepts up to three arguments. The flatMap method calls the  callback function one time for each element in the array. |
| `thisArg?` | `This` | An object to which the this keyword can refer in the callback function. If  thisArg is omitted, undefined is used as the this value. |

#### Returns

`U`[]

#### Inherited from

Array.flatMap

#### Defined in

node_modules/typescript/lib/lib.es2019.array.d.ts:70

___

### forEach

▸ **forEach**(`callbackfn`, `thisArg?`): `void`

Performs the specified action for each element in an array.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callbackfn` | (`value`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `index`: `number`, `array`: [`TestStep`](../wiki/models.tests.testStep.TestStep)[]) => `void` | A function that accepts up to three arguments. forEach calls the callbackfn function one time for each element in the array. |
| `thisArg?` | `any` | An object to which the this keyword can refer in the callbackfn function. If thisArg is omitted, undefined is used as the this value. |

#### Returns

`void`

#### Inherited from

Array.forEach

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1430

___

### includes

▸ **includes**(`searchElement`, `fromIndex?`): `boolean`

Determines whether an array includes a certain element, returning true or false as appropriate.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `searchElement` | [`TestStep`](../wiki/models.tests.testStep.TestStep) | The element to search for. |
| `fromIndex?` | `number` | The position in this array at which to begin searching for searchElement. |

#### Returns

`boolean`

#### Inherited from

Array.includes

#### Defined in

node_modules/typescript/lib/lib.es2016.array.include.d.ts:27

___

### indexOf

▸ **indexOf**(`searchElement`, `fromIndex?`): `number`

Returns the index of the first occurrence of a value in an array, or -1 if it is not present.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `searchElement` | [`TestStep`](../wiki/models.tests.testStep.TestStep) | The value to locate in the array. |
| `fromIndex?` | `number` | The array index at which to begin the search. If fromIndex is omitted, the search starts at index 0. |

#### Returns

`number`

#### Inherited from

Array.indexOf

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1391

___

### join

▸ **join**(`separator?`): `string`

Adds all the elements of an array into a string, separated by the specified separator string.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `separator?` | `string` | A string used to separate one element of the array from the next in the resulting string. If omitted, the array elements are separated with a comma. |

#### Returns

`string`

#### Inherited from

Array.join

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1334

___

### keys

▸ **keys**(): `IterableIterator`<`number`\>

Returns an iterable of keys in the array

#### Returns

`IterableIterator`<`number`\>

#### Inherited from

Array.keys

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:70

___

### lastIndexOf

▸ **lastIndexOf**(`searchElement`, `fromIndex?`): `number`

Returns the index of the last occurrence of a specified value in an array, or -1 if it is not present.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `searchElement` | [`TestStep`](../wiki/models.tests.testStep.TestStep) | The value to locate in the array. |
| `fromIndex?` | `number` | The array index at which to begin searching backward. If fromIndex is omitted, the search starts at the last index in the array. |

#### Returns

`number`

#### Inherited from

Array.lastIndexOf

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1397

___

### map

▸ **map**<`U`\>(`callbackfn`, `thisArg?`): `U`[]

Calls a defined callback function on each element of an array, and returns an array that contains the results.

#### Type parameters

| Name |
| :------ |
| `U` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callbackfn` | (`value`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `index`: `number`, `array`: [`TestStep`](../wiki/models.tests.testStep.TestStep)[]) => `U` | A function that accepts up to three arguments. The map method calls the callbackfn function one time for each element in the array. |
| `thisArg?` | `any` | An object to which the this keyword can refer in the callbackfn function. If thisArg is omitted, undefined is used as the this value. |

#### Returns

`U`[]

#### Inherited from

Array.map

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1436

___

### pop

▸ **pop**(): [`TestStep`](../wiki/models.tests.testStep.TestStep)

Removes the last element from an array and returns it.
If the array is empty, undefined is returned and the array is not modified.

#### Returns

[`TestStep`](../wiki/models.tests.testStep.TestStep)

#### Inherited from

Array.pop

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1312

___

### push

▸ **push**(...`items`): `number`

Appends new elements to the end of an array, and returns the new length of the array.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...items` | [`TestStep`](../wiki/models.tests.testStep.TestStep)[] | New elements to add to the array. |

#### Returns

`number`

#### Inherited from

Array.push

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1317

___

### reduce

▸ **reduce**(`callbackfn`): [`TestStep`](../wiki/models.tests.testStep.TestStep)

Calls the specified callback function for all the elements in an array. The return value of the callback function is the accumulated result, and is provided as an argument in the next call to the callback function.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callbackfn` | (`previousValue`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `currentValue`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `currentIndex`: `number`, `array`: [`TestStep`](../wiki/models.tests.testStep.TestStep)[]) => [`TestStep`](../wiki/models.tests.testStep.TestStep) | A function that accepts up to four arguments. The reduce method calls the callbackfn function one time for each element in the array. |

#### Returns

[`TestStep`](../wiki/models.tests.testStep.TestStep)

#### Inherited from

Array.reduce

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1454

▸ **reduce**(`callbackfn`, `initialValue`): [`TestStep`](../wiki/models.tests.testStep.TestStep)

#### Parameters

| Name | Type |
| :------ | :------ |
| `callbackfn` | (`previousValue`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `currentValue`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `currentIndex`: `number`, `array`: [`TestStep`](../wiki/models.tests.testStep.TestStep)[]) => [`TestStep`](../wiki/models.tests.testStep.TestStep) |
| `initialValue` | [`TestStep`](../wiki/models.tests.testStep.TestStep) |

#### Returns

[`TestStep`](../wiki/models.tests.testStep.TestStep)

#### Inherited from

Array.reduce

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1455

▸ **reduce**<`U`\>(`callbackfn`, `initialValue`): `U`

Calls the specified callback function for all the elements in an array. The return value of the callback function is the accumulated result, and is provided as an argument in the next call to the callback function.

#### Type parameters

| Name |
| :------ |
| `U` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callbackfn` | (`previousValue`: `U`, `currentValue`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `currentIndex`: `number`, `array`: [`TestStep`](../wiki/models.tests.testStep.TestStep)[]) => `U` | A function that accepts up to four arguments. The reduce method calls the callbackfn function one time for each element in the array. |
| `initialValue` | `U` | If initialValue is specified, it is used as the initial value to start the accumulation. The first call to the callbackfn function provides this value as an argument instead of an array value. |

#### Returns

`U`

#### Inherited from

Array.reduce

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1461

___

### reduceRight

▸ **reduceRight**(`callbackfn`): [`TestStep`](../wiki/models.tests.testStep.TestStep)

Calls the specified callback function for all the elements in an array, in descending order. The return value of the callback function is the accumulated result, and is provided as an argument in the next call to the callback function.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callbackfn` | (`previousValue`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `currentValue`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `currentIndex`: `number`, `array`: [`TestStep`](../wiki/models.tests.testStep.TestStep)[]) => [`TestStep`](../wiki/models.tests.testStep.TestStep) | A function that accepts up to four arguments. The reduceRight method calls the callbackfn function one time for each element in the array. |

#### Returns

[`TestStep`](../wiki/models.tests.testStep.TestStep)

#### Inherited from

Array.reduceRight

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1467

▸ **reduceRight**(`callbackfn`, `initialValue`): [`TestStep`](../wiki/models.tests.testStep.TestStep)

#### Parameters

| Name | Type |
| :------ | :------ |
| `callbackfn` | (`previousValue`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `currentValue`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `currentIndex`: `number`, `array`: [`TestStep`](../wiki/models.tests.testStep.TestStep)[]) => [`TestStep`](../wiki/models.tests.testStep.TestStep) |
| `initialValue` | [`TestStep`](../wiki/models.tests.testStep.TestStep) |

#### Returns

[`TestStep`](../wiki/models.tests.testStep.TestStep)

#### Inherited from

Array.reduceRight

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1468

▸ **reduceRight**<`U`\>(`callbackfn`, `initialValue`): `U`

Calls the specified callback function for all the elements in an array, in descending order. The return value of the callback function is the accumulated result, and is provided as an argument in the next call to the callback function.

#### Type parameters

| Name |
| :------ |
| `U` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callbackfn` | (`previousValue`: `U`, `currentValue`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `currentIndex`: `number`, `array`: [`TestStep`](../wiki/models.tests.testStep.TestStep)[]) => `U` | A function that accepts up to four arguments. The reduceRight method calls the callbackfn function one time for each element in the array. |
| `initialValue` | `U` | If initialValue is specified, it is used as the initial value to start the accumulation. The first call to the callbackfn function provides this value as an argument instead of an array value. |

#### Returns

`U`

#### Inherited from

Array.reduceRight

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1474

___

### reverse

▸ **reverse**(): [`TestStep`](../wiki/models.tests.testStep.TestStep)[]

Reverses the elements in an array in place.
This method mutates the array and returns a reference to the same array.

#### Returns

[`TestStep`](../wiki/models.tests.testStep.TestStep)[]

#### Inherited from

Array.reverse

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1339

___

### shift

▸ **shift**(): [`TestStep`](../wiki/models.tests.testStep.TestStep)

Removes the first element from an array and returns it.
If the array is empty, undefined is returned and the array is not modified.

#### Returns

[`TestStep`](../wiki/models.tests.testStep.TestStep)

#### Inherited from

Array.shift

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1344

___

### slice

▸ **slice**(`start?`, `end?`): [`TestStep`](../wiki/models.tests.testStep.TestStep)[]

Returns a copy of a section of an array.
For both start and end, a negative index can be used to indicate an offset from the end of the array.
For example, -2 refers to the second to last element of the array.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `start?` | `number` | The beginning index of the specified portion of the array.  If start is undefined, then the slice begins at index 0. |
| `end?` | `number` | The end index of the specified portion of the array. This is exclusive of the element at the index 'end'.  If end is undefined, then the slice extends to the end of the array. |

#### Returns

[`TestStep`](../wiki/models.tests.testStep.TestStep)[]

#### Inherited from

Array.slice

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1354

___

### some

▸ **some**(`predicate`, `thisArg?`): `boolean`

Determines whether the specified callback function returns true for any element of an array.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `predicate` | (`value`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `index`: `number`, `array`: [`TestStep`](../wiki/models.tests.testStep.TestStep)[]) => `unknown` | A function that accepts up to three arguments. The some method calls  the predicate function for each element in the array until the predicate returns a value  which is coercible to the Boolean value true, or until the end of the array. |
| `thisArg?` | `any` | An object to which the this keyword can refer in the predicate function.  If thisArg is omitted, undefined is used as the this value. |

#### Returns

`boolean`

#### Inherited from

Array.some

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1424

___

### sort

▸ **sort**(`compareFn?`): [`TestSteps`](../wiki/models.tests.testStep.TestSteps)

Sorts an array in place.
This method mutates the array and returns a reference to the same array.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `compareFn?` | (`a`: [`TestStep`](../wiki/models.tests.testStep.TestStep), `b`: [`TestStep`](../wiki/models.tests.testStep.TestStep)) => `number` | Function used to determine the order of the elements. It is expected to return  a negative value if the first argument is less than the second argument, zero if they're equal, and a positive  value otherwise. If omitted, the elements are sorted in ascending, ASCII character order.  ```ts  [11,2,22,1].sort((a, b) => a - b)  ``` |

#### Returns

[`TestSteps`](../wiki/models.tests.testStep.TestSteps)

#### Inherited from

Array.sort

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1365

___

### splice

▸ **splice**(`start`, `deleteCount?`): [`TestStep`](../wiki/models.tests.testStep.TestStep)[]

Removes elements from an array and, if necessary, inserts new elements in their place, returning the deleted elements.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `start` | `number` | The zero-based location in the array from which to start removing elements. |
| `deleteCount?` | `number` | The number of elements to remove. |

#### Returns

[`TestStep`](../wiki/models.tests.testStep.TestStep)[]

An array containing the elements that were deleted.

#### Inherited from

Array.splice

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1372

▸ **splice**(`start`, `deleteCount`, ...`items`): [`TestStep`](../wiki/models.tests.testStep.TestStep)[]

Removes elements from an array and, if necessary, inserts new elements in their place, returning the deleted elements.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `start` | `number` | The zero-based location in the array from which to start removing elements. |
| `deleteCount` | `number` | The number of elements to remove. |
| `...items` | [`TestStep`](../wiki/models.tests.testStep.TestStep)[] | Elements to insert into the array in place of the deleted elements. |

#### Returns

[`TestStep`](../wiki/models.tests.testStep.TestStep)[]

An array containing the elements that were deleted.

#### Inherited from

Array.splice

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1380

___

### toLocaleString

▸ **toLocaleString**(): `string`

Returns a string representation of an array. The elements are converted to string using their toLocaleString methods.

#### Returns

`string`

#### Inherited from

Array.toLocaleString

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1307

___

### toString

▸ **toString**(): `string`

Returns a string representation of an array.

#### Returns

`string`

#### Inherited from

Array.toString

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1303

___

### unshift

▸ **unshift**(...`items`): `number`

Inserts new elements at the start of an array, and returns the new length of the array.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...items` | [`TestStep`](../wiki/models.tests.testStep.TestStep)[] | Elements to insert at the start of the array. |

#### Returns

`number`

#### Inherited from

Array.unshift

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1385

___

### values

▸ **values**(): `IterableIterator`<[`TestStep`](../wiki/models.tests.testStep.TestStep)\>

Returns an iterable of values in the array

#### Returns

`IterableIterator`<[`TestStep`](../wiki/models.tests.testStep.TestStep)\>

#### Inherited from

Array.values

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:75

___

### from

▸ `Static` **from**<`T`\>(`arrayLike`): `T`[]

Creates an array from an array-like object.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `arrayLike` | `ArrayLike`<`T`\> | An array-like object to convert to an array. |

#### Returns

`T`[]

#### Inherited from

Array.from

#### Defined in

node_modules/typescript/lib/lib.es2015.core.d.ts:72

▸ `Static` **from**<`T`, `U`\>(`arrayLike`, `mapfn`, `thisArg?`): `U`[]

Creates an array from an iterable object.

#### Type parameters

| Name |
| :------ |
| `T` |
| `U` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `arrayLike` | `ArrayLike`<`T`\> | An array-like object to convert to an array. |
| `mapfn` | (`v`: `T`, `k`: `number`) => `U` | A mapping function to call on every element of the array. |
| `thisArg?` | `any` | Value of 'this' used to invoke the mapfn. |

#### Returns

`U`[]

#### Inherited from

Array.from

#### Defined in

node_modules/typescript/lib/lib.es2015.core.d.ts:80

▸ `Static` **from**<`T`\>(`iterable`): `T`[]

Creates an array from an iterable object.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> \| `ArrayLike`<`T`\> | An iterable object to convert to an array. |

#### Returns

`T`[]

#### Inherited from

Array.from

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:83

▸ `Static` **from**<`T`, `U`\>(`iterable`, `mapfn`, `thisArg?`): `U`[]

Creates an array from an iterable object.

#### Type parameters

| Name |
| :------ |
| `T` |
| `U` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> \| `ArrayLike`<`T`\> | An iterable object to convert to an array. |
| `mapfn` | (`v`: `T`, `k`: `number`) => `U` | A mapping function to call on every element of the array. |
| `thisArg?` | `any` | Value of 'this' used to invoke the mapfn. |

#### Returns

`U`[]

#### Inherited from

Array.from

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:91

___

### isArray

▸ `Static` **isArray**(`arg`): arg is any[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `arg` | `any` |

#### Returns

arg is any[]

#### Inherited from

Array.isArray

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1486

___

### of

▸ `Static` **of**<`T`\>(...`items`): `T`[]

Returns a new array from a set of elements.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...items` | `T`[] | A set of elements to include in the new array object. |

#### Returns

`T`[]

#### Inherited from

Array.of

#### Defined in

node_modules/typescript/lib/lib.es2015.core.d.ts:86
