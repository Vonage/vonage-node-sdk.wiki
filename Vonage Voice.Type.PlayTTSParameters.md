[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / PlayTTSParameters

# Type alias: PlayTTSParameters

> **PlayTTSParameters**: `object`

Represents parameters for playing Text-to-Speech (TTS) in a call.

## Type declaration

### language?

> `optional` **language**: [`TTSLanguages`](Vonage%20Voice.Enumeration.TTSLanguages.md) \| `string`

The language in which the text should be spoken. Optional.

### level?

> `optional` **level**: `string`

The audio level for the TTS playback. Optional.

### loop?

> `optional` **loop**: `number`

The number of times to loop the TTS playback. Optional.

### premium?

> `optional` **premium**: `boolean`

Indicates if premium TTS features should be used. Optional.

### style?

> `optional` **style**: `number`

The style or voice variant for the TTS. Optional.

### text

> **text**: `string`

The text to be converted to speech and played in the call.

### voiceName?

> `optional` **voiceName**: [`TTSVoices`](Vonage%20Voice.Enumeration.TTSVoices.md)

The name of the specific TTS voice to use. Optional.

## Source

[voice/lib/types/Parameters/PlayTTSParameters.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Parameters/PlayTTSParameters.ts#L6)
