[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / Application

# Type alias: Application

> **Application**: `object`

Represents an application configuration.

## Type declaration

### capabilities

> **capabilities**: `object`

Represents the capabilities configuration for an application.

### capabilities.bulk?

> `optional` **bulk**: [`CapabilityBulk`](Vonage%20JWT.Type.CapabilityBulk.md)

Bulk related configuration.

### capabilities.meetings?

> `optional` **meetings**: [`CapabilityMeetings`](Vonage%20JWT.Type.CapabilityMeetings.md)

Meetings related configuration.

### capabilities.messages?

> `optional` **messages**: [`CapabilityMessages`](Vonage%20JWT.Type.CapabilityMessages.md)

Messages/Dispatch related configuration.

### capabilities.rtc?

> `optional` **rtc**: [`CapabilityRTC`](Vonage%20JWT.Type.CapabilityRTC.md)

RTC/Conversation Service related configuration.

### capabilities.vbc?

> `optional` **vbc**: `unknown`

Specify the vbc capability to enable zero-rated calls for VBC number
programmability service applications. This is always an empty object.

### capabilities.verify?

> `optional` **verify**: [`CapabilityVerify`](Vonage%20JWT.Type.CapabilityVerify.md)

Verify related configuration.

### capabilities.voice?

> `optional` **voice**: [`CapabilityVoice`](Vonage%20JWT.Type.CapabilityVoice.md)

Voice related configuration.

### id?

> `optional` **id**: `string`

The application's unique ID.

### keys?

> `optional` **keys**: `object`

Represents the keys associated with an application.

### keys.publicKey?

> `optional` **publicKey**: `string`

The public key for the application.

#### Remarks

You can find this value in your Vonage developer dashboard [https://dashboard.nexmo.com/applications]

### name

> **name**: `string`

Friendly identifier for the application.

#### Remarks

This is not unique.

### privacy?

> `optional` **privacy**: `object`

Represents the privacy configuration for an application

### privacy.improveAi

> **improveAi**: `boolean`

Share content

#### Remarks

If set to true, Vonage may store and use your content and data for the
improvement of Vonage's AI-based services and technologies.

## Source

[applications/lib/types/Application.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/Application.ts#L11)
