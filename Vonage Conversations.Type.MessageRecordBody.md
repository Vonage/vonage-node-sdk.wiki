[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / MessageRecordBody

# Type alias: MessageRecordBody

> **MessageRecordBody**: `object`

## Type declaration

### beepEnd

> **beepEnd**: `boolean`

Play beep at the end of the recording

### beepStart

> **beepStart**: `boolean`

Play beep at the beginning of the recording

### channels

> **channels**: `number`

Number of channels

### detectSpeach

> **detectSpeach**: `boolean`

Detect speech

### format

> **format**: `string`

Audio format

### multiTrack

> **multiTrack**: `boolean`

Recording has multiple tracks

### recordId

> **recordId**: `string`

Recording ID

### split

> **split**: `boolean`

Split the audio

### streamed

> **streamed**: `boolean`

Audio is streamed

### transcription

> **transcription**: `object`

Transcription settings

### transcription.language

> **language**: `string`

Transcription language

### transcription.sentimentAnalysis

> **sentimentAnalysis**: `boolean`

Include sentiment analysis

### validity

> **validity**: `number`

Recording URL

## Source

[conversations/lib/types/messageRecordBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/messageRecordBody.ts#L1)
