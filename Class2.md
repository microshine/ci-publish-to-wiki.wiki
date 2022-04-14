# Class: Class2

Represents Class2

```asn
CertificateTemplateOID ::= SEQUENCE {
   templateID              OBJECT IDENTIFIER,
   templateMajorVersion    INTEGER (0..4294967295) OPTIONAL,
   templateMinorVersion    INTEGER (0..4294967295) OPTIONAL
}
```

## Hierarchy

- [`Class1`](../wiki/Class1)

  ↳ **`Class2`**

## Table of contents

### Constructors

- [constructor](../wiki/Class2#constructor-1)

### Properties

- [name](../wiki/Class2#name-1)

### Methods

- [assert](../wiki/Class2#assert-1)
- [default](../wiki/Class2#default-1)
- [genericFunction](../wiki/Class2#genericfunction-1)
- [getPinter](../wiki/Class2#getpinter-1)
- [isEqual](../wiki/Class2#isequal-1)
- [protectedMethod](../wiki/Class2#protectedmethod-1)
- [publicMethod](../wiki/Class2#publicmethod-1)

## Constructors

### <a id="constructor-1" name="constructor-1"></a> constructor

• **new Class2**()

#### Inherited from

[Class1](../wiki/Class1).[constructor](../wiki/Class1#constructor-1)

## Properties

### <a id="name-1" name="name-1"></a> name

• **name**: `string` = `"Class2"`

The name of the object

#### Overrides

[Class1](../wiki/Class1).[name](../wiki/Class1#name-1)

#### Defined in

[Class2.ts:18](https://github.com/microshine/ci-publish-to-wiki/blob/8d614c8/src/Class2.ts#L18)

## Methods

### <a id="assert-1" name="assert-1"></a> assert

▸ **assert**(`data`): asserts data is Class2

Validates that incoming parameter is type of [Class2](../wiki/Class2)

**`throws`** Throws TypeError if `data` is not [Class2](../wiki/Class2)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `unknown` | Any data |

#### Returns

asserts data is Class2

#### Defined in

[Class2.ts:54](https://github.com/microshine/ci-publish-to-wiki/blob/8d614c8/src/Class2.ts#L54)

___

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

#### Inherited from

[Class1](../wiki/Class1).[default](../wiki/Class1#default-1)

#### Defined in

[Class1.ts:28](https://github.com/microshine/ci-publish-to-wiki/blob/8d614c8/src/Class1.ts#L28)

___

### <a id="genericfunction-1" name="genericfunction-1"></a> genericFunction

▸ **genericFunction**<`T`\>(`defaultValue`): [`GenericType`](../wiki/Exports#generictype-1)<`T`\>

Generic function declaration

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Base`](../wiki/Base)<`T`\> |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `defaultValue` | `T` | Default value |

#### Returns

[`GenericType`](../wiki/Exports#generictype-1)<`T`\>

Map with preset default value

#### Defined in

[Class2.ts:43](https://github.com/microshine/ci-publish-to-wiki/blob/8d614c8/src/Class2.ts#L43)

___

### <a id="getpinter-1" name="getpinter-1"></a> getPinter

▸ **getPinter**(): [`Printer`](../wiki/Printer)

#### Returns

[`Printer`](../wiki/Printer)

#### Inherited from

[Class1](../wiki/Class1).[getPinter](../wiki/Class1#getpinter-1)

#### Defined in

[Base.ts:9](https://github.com/microshine/ci-publish-to-wiki/blob/8d614c8/src/Base.ts#L9)

___

### <a id="isequal-1" name="isequal-1"></a> isEqual

▸ **isEqual**(`other`): other is Class2

Compares the current object with the other object

**`example`**
Some text for the example
```ts
const class2 = new Class2();

if (class2.isEqual(otherClass)) {
  // do something
}
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `other` | `unknown` | Other object |

#### Returns

other is Class2

Returns `true` if objects are equal

#### Defined in

[Class2.ts:34](https://github.com/microshine/ci-publish-to-wiki/blob/8d614c8/src/Class2.ts#L34)

___

### <a id="protectedmethod-1" name="protectedmethod-1"></a> protectedMethod

▸ `Protected` **protectedMethod**(`param?`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param?` | `number` |

#### Returns

`string`

#### Inherited from

[Class1](../wiki/Class1).[protectedMethod](../wiki/Class1#protectedmethod-1)

#### Defined in

[Class1.ts:11](https://github.com/microshine/ci-publish-to-wiki/blob/8d614c8/src/Class1.ts#L11)

___

### <a id="publicmethod-1" name="publicmethod-1"></a> publicMethod

▸ **publicMethod**(`param`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | `string` |

#### Returns

`string`

#### Inherited from

[Class1](../wiki/Class1).[publicMethod](../wiki/Class1#publicmethod-1)

#### Defined in

[Class1.ts:7](https://github.com/microshine/ci-publish-to-wiki/blob/8d614c8/src/Class1.ts#L7)
