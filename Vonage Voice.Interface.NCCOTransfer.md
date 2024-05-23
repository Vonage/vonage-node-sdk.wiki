[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / NCCOTransfer

# Interface: NCCOTransfer

Represents a Nexmo Call Control Object (NCCO) transfer action.

## Properties

### action

> **action**: `string`

The action type, which is 'transfer'.

#### Source

[voice/lib/interfaces/NCCO/Transfer.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/interfaces/NCCO/Transfer.ts#L10)

***

### destination

> **destination**: `object`

The destination of the transfer, including the type and NCCO actions.

#### ncco

> **ncco**: [`NCCOAction`](Vonage%20Voice.Type.NCCOAction.md)[]

The NCCO actions to be executed at the destination.

#### type

> **type**: `string`

The type of destination, which is 'ncco'.

#### Source

[voice/lib/interfaces/NCCO/Transfer.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/interfaces/NCCO/Transfer.ts#L15)
