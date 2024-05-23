[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / ModifyCallRequestParameters

# Type alias: ModifyCallRequestParameters

> **ModifyCallRequestParameters**: [`EarmuffCallParameters`](Vonage%20Voice.Type.EarmuffCallParameters.md) \| [`HangupCallParameters`](Vonage%20Voice.Type.HangupCallParameters.md) \| [`MuteCallParameters`](Vonage%20Voice.Type.MuteCallParameters.md) \| [`TransferCallParameters`](Vonage%20Voice.Type.TransferCallParameters.md) \| [`UnearmuffCallParameters`](Vonage%20Voice.Type.UnearmuffCallParameters.md) \| [`UnmuteCallParameters`](Vonage%20Voice.Type.UnmuteCallParameters.md)

Represents the parameters for modifying a call, including actions like
earmuff, hangup, mute, transfer, unearmuff, and unmute.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Source

[voice/lib/types/Requests/ModifyCallRequest.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Requests/ModifyCallRequest.ts#L18)
