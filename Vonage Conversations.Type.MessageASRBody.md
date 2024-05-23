[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / MessageASRBody

# Type alias: MessageASRBody

> **MessageASRBody**: `object`

## Type declaration

### asr

> **asr**: `object`

ASR Result

### asr.asrId

> **asrId**: `string`

ASR Id

### asr.callId

> **callId**: `string`

ASR Call Id

### asr.endTime?

> `optional` **endTime**: `string`

ASR End Time

#### Remarks

Present only when recording is done

### asr.error

> **error**: `string`

ASR Error

### asr.format?

> `optional` **format**: `string`

ASR Audio Format

#### Remarks

Present only when recording is done

### asr.mediaServiceUUID?

> `optional` **mediaServiceUUID**: `string`

ASR Media Service UUID

#### Remarks

Present only when recording is done

### asr.result?

> `optional` **result**: [`ASRResult`](Vonage%20Conversations.Type.ASRResult.md)[]

ASR Results

#### Remarks

Present only when recording is happening

### asr.size?

> `optional` **size**: `number`

ASR File size

#### Remarks

Present only when recording is done

### asr.startTime?

> `optional` **startTime**: `string`

ASR Start Time

#### Remarks

Present only when recording is done

### asr.timeoutReason?

> `optional` **timeoutReason**: `string`

ASR Timeout Reason

#### Remarks

Present only when recording is happening

### channel

> **channel**: [`MessageChannelBody`](Vonage%20Conversations.Type.MessageChannelBody.md)

Channel Information

## Source

[conversations/lib/types/messageASRBody.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/messageASRBody.ts#L15)
