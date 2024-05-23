[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / StreamAudioRequest

# Type alias: StreamAudioRequest

> **StreamAudioRequest**: `object` & `Omit`\<`StreamAudioParameters`, `"streamUrl"`\>

Represents the parameters for streaming audio during a call.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### stream\_url

> **stream\_url**: `string`[]

An array of stream URLs for the audio source.

## Source

[voice/lib/types/Requests/StreamAudioRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Requests/StreamAudioRequest.ts#L10)
