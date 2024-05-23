[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / NCCOBuilder

# Class: NCCOBuilder

A builder class for creating Nexmo Call Control Objects (NCCOs).

## Constructors

### new NCCOBuilder()

> **new NCCOBuilder**(): [`NCCOBuilder`](Vonage%20Voice.Class.NCCOBuilder.md)

#### Returns

[`NCCOBuilder`](Vonage%20Voice.Class.NCCOBuilder.md)

## Properties

### actions

> `protected` **actions**: [`NCCOAction`](Vonage%20Voice.Type.NCCOAction.md)[] = `[]`

#### Source

[voice/lib/classes/NCCO/NCCOBuilder.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/NCCOBuilder.ts#L8)

## Methods

### addAction()

> **addAction**(`action`): [`NCCOBuilder`](Vonage%20Voice.Class.NCCOBuilder.md)

Add an action to the NCCO builder.

#### Parameters

• **action**: [`NCCOAction`](Vonage%20Voice.Type.NCCOAction.md)

The action to add to the NCCO.

#### Returns

[`NCCOBuilder`](Vonage%20Voice.Class.NCCOBuilder.md)

- The NCCO builder instance (for method chaining).

#### Source

[voice/lib/classes/NCCO/NCCOBuilder.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/NCCOBuilder.ts#L16)

***

### build()

> **build**(): [`NCCOAction`](Vonage%20Voice.Type.NCCOAction.md)[]

Build the NCCO by serializing the added actions.

#### Returns

[`NCCOAction`](Vonage%20Voice.Type.NCCOAction.md)[]

- The built NCCO, which is an array of actions.

#### Source

[voice/lib/classes/NCCO/NCCOBuilder.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/NCCOBuilder.ts#L31)
