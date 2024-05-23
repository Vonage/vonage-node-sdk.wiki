[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / TransferCallParameters

# Type alias: TransferCallParameters

> **TransferCallParameters**: `object`

Represents parameters for transferring a call to another destination.

## Type declaration

### action

> **action**: `"transfer"`

The action type indicating a call transfer.

### destination

> **destination**: `object` & `XOR`\<`TransferWithURL`, `TransferWithNCCO`\>

The destination of the transfer, which can be specified using NCCO or a URL.

#### Type declaration

##### type

> **type**: `"ncco"`

The type of destination, either 'ncco' for NCCO-based transfer or 'url' for URL-based transfer.

## Source

[voice/lib/types/Parameters/TransferCallParameters.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Parameters/TransferCallParameters.ts#L21)
