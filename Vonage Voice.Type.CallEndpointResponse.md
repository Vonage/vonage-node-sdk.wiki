[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / CallEndpointResponse

# Type alias: CallEndpointResponse

> **CallEndpointResponse**: [`PhoneEndpoint`](Vonage%20Voice.Type.PhoneEndpoint.md) \| [`WebsocketEndpoint`](Vonage%20Voice.Type.WebsocketEndpoint.md) \| [`SIPEndpoint`](Vonage%20Voice.Type.SIPEndpoint.md) \| [`VBCEndpoint`](Vonage%20Voice.Type.VBCEndpoint.md)

Represents the response for a call endpoint, which can be one of the following:
- Phone endpoint
- Websocket endpoint
- SIP endpoint
- VBC (Vonage Business Cloud) endpoint

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Source

[voice/lib/types/Responses/CallEndpointResponse.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Responses/CallEndpointResponse.ts#L19)
