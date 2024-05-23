[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / PlayTTSRequest

# Type alias: PlayTTSRequest

> **PlayTTSRequest**: `object` & `Omit`\<[`PlayTTSParameters`](Vonage%20Voice.Type.PlayTTSParameters.md), `"voiceName"`\>

Represents the parameters for playing text-to-speech (TTS) during a call.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### voice\_name?

> `optional` **voice\_name**: [`TTSVoices`](Vonage%20Voice.Enumeration.TTSVoices.md)

The name of the TTS voice to use for speech synthesis.

## Source

[voice/lib/types/Requests/PlayTTSRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Requests/PlayTTSRequest.ts#L11)
