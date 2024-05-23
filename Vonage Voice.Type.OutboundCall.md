[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / OutboundCall

# Type alias: OutboundCall

> **OutboundCall**: [`CallWithNCCO`](Vonage%20Voice.Type.CallWithNCCO.md) \| [`CallWithAnswerURL`](Vonage%20Voice.Type.CallWithAnswerURL.md)

Represents an outbound call, which can either include an answer URL (for simple call scenarios)
or an NCCO (Nexmo Call Control Object) for more complex call scenarios. Depending on the use case,
it can be either a `CallWithAnswerURL` or a `CallWithNCCO`.

## Source

[voice/lib/types/OutboundCall.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/OutboundCall.ts#L9)
