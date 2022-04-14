# Class: Class1

## Hierarchy

- [`Base`](../wiki/Base)

  ↳ **`Class1`**

  ↳↳ [`Class2`](../wiki/Class2)

## Table of contents

### Constructors

- [constructor](../wiki/Class1#constructor-1)

### Properties

- [name](../wiki/Class1#name-1)

### Methods

- [default](../wiki/Class1#default-1)
- [getPinter](../wiki/Class1#getpinter-1)
- [protectedMethod](../wiki/Class1#protectedmethod-1)
- [publicMethod](../wiki/Class1#publicmethod-1)

## Constructors

### <a id="constructor-1" name="constructor-1"></a> constructor

• **new Class1**()

#### Inherited from

[Base](../wiki/Base).[constructor](../wiki/Base#constructor-1)

## Properties

### <a id="name-1" name="name-1"></a> name

• **name**: `string` = `"Class1"`

The name of the object

#### Overrides

[Base](../wiki/Base).[name](../wiki/Base#name-1)

#### Defined in

[Class1.ts:5](https://github.com/microshine/ci-publish-to-wiki/blob/87bb8ee/src/Class1.ts#L5)

## Methods

### <a id="default-1" name="default-1"></a> default

▸ **default**(`name`, `value?`, `required?`): `void`

Usage of default parameters

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `name` | `string` \| `symbol` | `undefined` | Some name |
| `value` | `number` | `0` | Some value |
| `required?` | `boolean` | `undefined` | Determine if `value` is required |

#### Returns

`void`

#### Defined in

[Class1.ts:28](https://github.com/microshine/ci-publish-to-wiki/blob/87bb8ee/src/Class1.ts#L28)

___

### <a id="getpinter-1" name="getpinter-1"></a> getPinter

▸ **getPinter**(): [`Printer`](../wiki/Printer)

#### Returns

[`Printer`](../wiki/Printer)

#### Inherited from

[Base](../wiki/Base).[getPinter](../wiki/Base#getpinter-1)

#### Defined in

[Base.ts:9](https://github.com/microshine/ci-publish-to-wiki/blob/87bb8ee/src/Base.ts#L9)

___

### <a id="protectedmethod-1" name="protectedmethod-1"></a> protectedMethod

▸ `Protected` **protectedMethod**(`param?`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param?` | `number` |

#### Returns

`string`

#### Defined in

[Class1.ts:11](https://github.com/microshine/ci-publish-to-wiki/blob/87bb8ee/src/Class1.ts#L11)

___

### <a id="publicmethod-1" name="publicmethod-1"></a> publicMethod

▸ **publicMethod**(`param`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | `string` |

#### Returns

`string`

#### Defined in

[Class1.ts:7](https://github.com/microshine/ci-publish-to-wiki/blob/87bb8ee/src/Class1.ts#L7)
