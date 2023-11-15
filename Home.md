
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
- [checkValidity](#checkvalidity)
- [equals](#equals)
- [format](#format)
- [getValidity](#getvalidity)
- [hashCode](#hashcode)
- [toArray](#toarray)
- [toJSON](#tojson)
- [toString](#tostring)
- [create](#create)
- [from](#from)
- [getCheckDigit](#getcheckdigit)

## Constructors

### constructor

• **new CNPJ**(`digits?`): [`CNPJ`]()

Creates a new immutable instance of CNPJ.

#### Parameters

| Name     | Type                   | Default value | Description            |
| :------- | :--------------------- | :------------ | :--------------------- |
| `digits` | `Iterable`\<`number`\> | `[]`          | The digits of the CNPJ |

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

A seed for the hashing algorithm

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

The number of digits in the CPF.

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

### checkValidity

▸ **checkValidity**(): `boolean`

Check if the CNPJ is valid. A CNPJ is valid if they have 11 digits and
the two last digits satisfies the [validation algorithm][CNPJ].

[CNPJ]: https://pt.wikipedia.org/wiki/Cadastro_Nacional_da_Pessoa_Jur%C3%ADdica#Pseudoc%C3%B3digo

#### Returns

`boolean`

`true` if the CNPJ is valid, `false` otherwise.

---

### equals

▸ **equals**(`other`): `boolean`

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

a formatted string.

---

### getValidity

▸ **getValidity**(): `Object`

Returns an object that represents the state of validity of the CPF, with
the following properties:

- `valueMissing`: true if the count of CPF digits is zero;
- `tooShort`: true if the count of CPF digits between, inclusively, one
  and thirteen;
- `typeMismatch`: true if the number of digits is fourteen but the
  checkdigit algorithm fails.

#### Returns

`Object`

the validity state of the CNPJ.

| Name           | Type      |
| :------------- | :-------- |
| `tooShort`     | `boolean` |
| `typeMismatch` | `boolean` |
| `valueMissing` | `boolean` |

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

a new array witht the digits.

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

#### Returns

`string`

a string representation of an object.

---

### create

▸ **create**(): [`CNPJ`]()

Creates new valid CNPJ instance of random numbers.

#### Returns

[`CNPJ`]()

a CNPJ instance.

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

a CNPJ instance.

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

the check digit.
