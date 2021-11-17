# Class: CNPJ

An immutable class to represent CNPJ documents.

## Implements

- `Evaluable`

## Table of contents

### Constructors

- [constructor](#constructor)

### Properties

- [digits](#digits)
- [hash](#hash)
- [Nil](#nil)
- [weights](#weights)

### Accessors

- [size](#size)

### Methods

- [[Symbol.iterator]](#[symbol.iterator])
- [checkValidity](#checkvalidity)
- [equals](#equals)
- [format](#format)
- [hashCode](#hashcode)
- [toArray](#toarray)
- [toJSON](#tojson)
- [toString](#tostring)
- [create](#create)
- [digit](#digit)
- [from](#from)

## Constructors

### constructor

• **new CNPJ**(`digits`)

Creates a new immutable instance of CNPJ.

#### Parameters

| Name     | Type                | Description            |
| :------- | :------------------ | :--------------------- |
| `digits` | `Iterable`<number\> | The digits of the CNPJ |

## Properties

### digits

• `Private` `Readonly` **digits**: `number`[]

---

### hash

• `Private` `Readonly` **hash**: `number`

---

### Nil

▪ `Static` `Readonly` **Nil**: [CNPJ](#)

An empty instance of CNPJ.

---

### weights

▪ `Static` `Private` `Readonly` **weights**: `number`[]

## Accessors

### size

• `get` **size**(): `number`

The number of digits in the CNPJ.

#### Returns

`number`

## Methods

### [Symbol.iterator]

▸ **[Symbol.iterator]**(): `Generator`<number, void, void\>

#### Returns

`Generator`<number, void, void\>

---

### checkValidity

▸ **checkValidity**(): `boolean`

Check if the CNPJ is valid. A CNPJ is valid if they have 11 digits and
the two last digits satisfies the [validation algorithm][cnpj].

[cnpj]: https://pt.wikipedia.org/wiki/Cadastro_Nacional_da_Pessoa_Jur%C3%ADdica#Pseudoc%C3%B3digo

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

▸ `Static` **create**(): [CNPJ](#)

Creates new valid CNPJ instance of random numbers.

#### Returns

[CNPJ](#)

a CNPJ instance.

---

### digit

▸ `Static` `Private` **digit**(`digits`): `number`

Returns the CNPJ check digit from the given digits.

#### Parameters

| Name     | Type       |
| :------- | :--------- |
| `digits` | `number`[] |

#### Returns

`number`

the check digit.

---

### from

▸ `Static` **from**(`formatted`): [CNPJ](#)

Creates a CNPJ instance from an string. The string can be formatted or not.
If not enough digits are found on the string, an incomplete CNPJ will be
returned.

#### Parameters

| Name        | Type     |
| :---------- | :------- |
| `formatted` | `string` |

#### Returns

[CNPJ](#)

a CNPJ instance.
