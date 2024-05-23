[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / URLTransfer

# Interface: URLTransfer

Represents a Nexmo Call Control Object (NCCO) URL transfer action.

## Properties

### action

> **action**: `string`

The action type, which is 'transfer'.

#### Source

[voice/lib/interfaces/NCCO/Transfer.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/interfaces/NCCO/Transfer.ts#L35)

***

### destination

> **destination**: `object`

The destination of the transfer, including the type and URL.

#### type

> **type**: `string`

The type of destination, which is 'url'.

#### url

> **url**: `string`[]

The URL to which the call will be transferred.

#### Source

[voice/lib/interfaces/NCCO/Transfer.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/interfaces/NCCO/Transfer.ts#L40)
