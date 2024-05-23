[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / MessageSIPHangupBody

# Type alias: MessageSIPHangupBody

> **MessageSIPHangupBody**: `object` & [`MessageSIPDirectionBody`](Vonage%20Conversations.Type.MessageSIPDirectionBody.md)

Standard SIP and RTC

## Remarks

This is the same body for RTC and SIP

## Type declaration

### bandwidth

> **bandwidth**: `object`

Bandwidth of the call

### bandwidth.byteIn

> **byteIn**: `number`

Total number of bytes received

### bandwidth.byteOut

> **byteOut**: `number`

Total number of bytes sent

### quality

> **quality**: `object`

Quality of the call

### quality.flawTotal

> **flawTotal**: `number`

Total number of packets that had flaws

### quality.jitterBurstRate

> **jitterBurstRate**: `number`

Average amount of jitter burst

### quality.jitterLossRate

> **jitterLossRate**: `number`

Average amount of jitter loss

### quality.jitterMaxVar

> **jitterMaxVar**: `number`

Most amount ofjitter

### quality.jitterMinVar

> **jitterMinVar**: `number`

Least amount of jitter

### quality.mosScore

> **mosScore**: `number`

The MOS score of the call

### quality.packetCnt

> **packetCnt**: `number`

Total number of packets

### quality.packetLossPerc

> **packetLossPerc**: `number`

Total number of packets lost

### quality.qualityPercentage

> **qualityPercentage**: `number`

The percentage of the call that was not silence

### reason

> **reason**: `object`

The reason of the call hangup

### reason.code

> **code**: `string`

The SIP reason Code of the call

### reason.sipCode

> **sipCode**: `string`

The SIP code of the call

### reason.text

> **text**: `string`

The reason of the call

## Source

[conversations/lib/types/messageSIPHangupBody.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/messageSIPHangupBody.ts#L8)
