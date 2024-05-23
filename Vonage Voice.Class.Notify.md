[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / Notify

# Class: Notify

Represents a Notify action in an NCCO.

## Implements

- `NotifyAction`
- `Serializable`

## Constructors

### new Notify()

> **new Notify**(`payload`, `eventUrl`, `eventMethod`?): [`Notify`](Vonage%20Voice.Class.Notify.md)

Creates a new Notify action.

#### Parameters

• **payload**

The payload data to send with the notification.

• **eventUrl**: `string`

The URL where the notification events will be sent.

• **eventMethod?**: `string`

The HTTP method for sending notification events (e.g., "POST").

#### Returns

[`Notify`](Vonage%20Voice.Class.Notify.md)

#### Source

[voice/lib/classes/NCCO/Notify.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Notify.ts#L23)

## Properties

### action

> **action**: [`NOTIFY`](Vonage%20Voice.Enumeration.NCCOActions.md#notify) = `NCCOActions.NOTIFY`

#### Implementation of

`NotifyAction.action`

#### Source

[voice/lib/classes/NCCO/Notify.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Notify.ts#L9)

***

### eventMethod?

> `optional` **eventMethod**: `string`

#### Implementation of

`NotifyAction.eventMethod`

#### Source

[voice/lib/classes/NCCO/Notify.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Notify.ts#L14)

***

### eventUrl

> **eventUrl**: `string`[]

#### Implementation of

`NotifyAction.eventUrl`

#### Source

[voice/lib/classes/NCCO/Notify.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Notify.ts#L13)

***

### payload

> **payload**: `object`

#### Index signature

 \[`key`: `string`\]: `string`

#### Implementation of

`NotifyAction.payload`

#### Source

[voice/lib/classes/NCCO/Notify.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Notify.ts#L10)

## Methods

### serializeToNCCO()

> **serializeToNCCO**(): `NotifyAction`

Serialize the Notify action to an NCCO-compatible format.

#### Returns

`NotifyAction`

- The serialized Notify action.

#### Implementation of

`Serializable.serializeToNCCO`

#### Source

[voice/lib/classes/NCCO/Notify.ts:41](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Notify.ts#L41)
