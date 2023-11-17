# Class: CNPJ

An immutable class to represent CNPJ documents.

## Implements

- `Evaluable`

## Table of contents

### Constructors

- [constructor](#constructor)

### Properties

- [#digits](##digits)
- [#hashCode](##hashcode)
- [#seed](##seed)
- [#weights](##weights)
- [Nil](#nil)

### Accessors

- [length](#length)
- [size](#size)

### Methods

- [[iterator]](#[iterator])
- [at](#at)
- [checkValidity](#checkvalidity)
- [equals](#equals)
- [format](#format)
- [getValidity](#getvalidity)
- [hashCode](#hashcode)
- [toArray](#toarray)
- [toJSON](#tojson)
- [toString](#tostring)
- [with](#with)
- [create](#create)
- [from](#from)
- [getCheckDigit](#getcheckdigit)

## Constructors

### constructor

• **new CNPJ**(`numbers?`): [`CNPJ`]()

Creates a new immutable instance of CNPJ.

#### Parameters

| Name      | Type                   | Default value |
| :-------- | :--------------------- | :------------ |
| `numbers` | `Iterable`\<`number`\> | `[]`          |

#### Returns

[`CNPJ`]()

## Properties

### #digits

• `Private` **#digits**: `number`[] = `[]`

---

### #hashCode

• `Private` **#hashCode**: `null` \| `number` = `null`

---

### #seed

▪ `Static` `Private` **#seed**: `number`

---

### #weights

▪ `Static` `Private` **#weights**: `number`[]

---

### Nil

▪ `Static` `Readonly` **Nil**: [`CNPJ`]()

An empty instance of CNPJ.

## Accessors

### length

• `get` **length**(): `number`

The number of digits in the CNPJ.

#### Returns

`number`

---

### size

• `get` **size**(): `number`

The number of digits in the CNPJ.

#### Returns

`number`

**`Deprecated`**

Use `length` property instead

## Methods

### [iterator]

▸ **[iterator]**(): `Generator`\<`number`, `void`, `void`\>

Iterates over the digits of the CNPJ.

#### Returns

`Generator`\<`number`, `void`, `void`\>

---

### at

▸ **at**(`index`): `undefined` \| `number`

Returns the digit located at the specified index. Negative integers count
back from the last digit in the current CNPJ.

#### Parameters

| Name    | Type     |
| :------ | :------- |
| `index` | `number` |

#### Returns

`undefined` \| `number`

---

### checkValidity

▸ **checkValidity**(): `boolean`

Check if the CNPJ is valid. A CNPJ is valid if they have 14 digits and
the two last digits satisfies the [validation algorithm][CNPJ].

[CNPJ]: https://pt.wikipedia.org/wiki/Cadastro_Nacional_da_Pessoa_Jur%C3%ADdica#Pseudoc%C3%B3digo

#### Returns

`boolean`

---

### equals

▸ **equals**(`other`): `boolean`

Returns`true` if the given value is equal to this CNPJ, `false` otherwise.
Two CNPJs are equal if they have the same sequence of digits.

#### Parameters

| Name    | Type      |
| :------ | :-------- |
| `other` | `unknown` |

#### Returns

`boolean`

#### Implementation of

Evaluable.equals

---

### format

▸ **format**(): `string`

Formats the CNPJ in the standard pattern "##.###.###/####-##".

#### Returns

`string`

---

### getValidity

▸ **getValidity**(): [`CNPJValidityStateFlags`](#type-cnpjvaliditystateflags)

Returns an object that represents the state of validity of the CNPJ.

#### Returns

[`CNPJValidityStateFlags`](#type-cnpjvaliditystateflags)

---

### hashCode

▸ **hashCode**(): `number`

#### Returns

`number`

#### Implementation of

Evaluable.hashCode

---

### toArray

▸ **toArray**(): `number`[]

Returns the CNPJ digits in an array.

#### Returns

`number`[]

---

### toJSON

▸ **toJSON**(): `string`

Serializes the CNPJ into JSON. Returns a string with all the digits of the
CNPJ.

#### Returns

`string`

an string with the digits.

---

### toString

▸ **toString**(): `string`

Returns a string representation of an object.

#### Returns

`string`

---

### with

▸ **with**(`index`, `digit`): [`CNPJ`]()

Returns a copy of the CNPJ with the digit at the provided index overwritten
with the given value. If the index is negative, then it replaces from the
end of the array. If the index after normalization is out of bounds,
a `RangeError` is thrown.

#### Parameters

| Name    | Type     |
| :------ | :------- |
| `index` | `number` |
| `digit` | `number` |

#### Returns

[`CNPJ`]()

---

### create

▸ **create**(): [`CNPJ`]()

Creates new valid CNPJ instance of random numbers.

#### Returns

[`CNPJ`]()

---

### from

▸ **from**(`formatted`): [`CNPJ`]()

Creates a CNPJ instance from an string. The string can be formatted or not.
If not enough digits are found on the string, an incomplete CNPJ will be
returned.

#### Parameters

| Name        | Type     |
| :---------- | :------- |
| `formatted` | `string` |

#### Returns

[`CNPJ`]()

---

### getCheckDigit

▸ **getCheckDigit**(`digits`, `start?`, `end?`): `number`

Returns the CNPJ check digit from the given digits.

#### Parameters

| Name     | Type                | Default value   |
| :------- | :------------------ | :-------------- |
| `digits` | readonly `number`[] | `undefined`     |
| `start`  | `number`            | `0`             |
| `end`    | `number`            | `digits.length` |

#### Returns

`number`

# Type: CNPJValidityStateFlags

Ƭ **CNPJValidityStateFlags**: `Object`

Represents the state of validity of the CNPJ.

#### Type declaration

| Name           | Type      | Description                                                                                      |
| :------------- | :-------- | :----------------------------------------------------------------------------------------------- |
| `tooShort`     | `boolean` | Flagged as `true` if the count of CNPJ digits between, inclusively, one and fourteen.            |
| `typeMismatch` | `boolean` | Flagged as `true` if the number of digits is eleven but the [check digit algorithm][CNPJ] fails. |
| `valueMissing` | `boolean` | Flagged as `true` if the count of CNPJ digits is zero.                                           |

[CNPJ]: https://pt.wikipedia.org/wiki/Cadastro_Nacional_da_Pessoa_Jur%C3%ADdica#Pseudoc%C3%B3digo
