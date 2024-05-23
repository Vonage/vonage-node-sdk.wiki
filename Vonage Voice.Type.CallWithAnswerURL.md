[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / CallWithAnswerURL

# Type alias: CallWithAnswerURL

> **CallWithAnswerURL**: [`CommonOutboundCall`](Vonage%20Voice.Type.CommonOutboundCall.md) & `object`

Represents an outbound call with an answer URL, including common call properties and the answer URL information.

## Type declaration

### answerMethod?

> `optional` **answerMethod**: [`HttpMethod`](Vonage%20Voice.Enumeration.HttpMethod.md)

The HTTP method used to send events to the answer URL(s), typically "GET" or "POST."

### answerUrl

> **answerUrl**: `string`[]

The URL(s) to which call events should be sent when the call is answered.

## Source

[voice/lib/types/CallWithAnswerURL.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/CallWithAnswerURL.ts#L7)
