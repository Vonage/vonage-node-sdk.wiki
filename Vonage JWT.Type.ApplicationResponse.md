[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / ApplicationResponse

# Type alias: ApplicationResponse

> **ApplicationResponse**: `object` & [`Application`](Vonage%20JWT.Type.Application.md)

Represents a response containing application information.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Link

https://developer.vonage.com/en/api/application.v2#getApplication

## See

[Application](Vonage%20JWT.Type.Application.md)

## Type declaration

### \_links?

> `optional` **\_links**: `Pick`\<[`APILinks`](Vonage%20Server%20Client.Type.APILinks.md), `"_links"`\>

### capabilities

> **capabilities**: `object`

Capabilities configuration for the application.

### capabilities.bulk

> **bulk**: [`CapabilityBulkResponse`](Vonage%20JWT.Type.CapabilityBulkResponse.md)

Bulk related configuration.

### capabilities.meetings

> **meetings**: [`CapabilityMeetingsResponse`](Vonage%20JWT.Type.CapabilityMeetingsResponse.md)

Meetings related configuration.

### capabilities.messages

> **messages**: [`CapabilityMessagesResponse`](Vonage%20JWT.Type.CapabilityMessagesResponse.md)

Messages/Dispatch related configuration.

### capabilities.rtc

> **rtc**: [`CapabilityRTCResponse`](Vonage%20JWT.Type.CapabilityRTCResponse.md)

RTC/Conversation Service related configuration.

### capabilities.vbc

> **vbc**: `unknown`

Specify the vbc capability to enable zero-rated calls for VBC number
programmability service applications. This is always an empty object.

### capabilities.verify

> **verify**: [`CapabilityVerifyResponse`](Vonage%20JWT.Type.CapabilityVerifyResponse.md)

Verify related configuration.

### capabilities.voice

> **voice**: [`CapabilityVoiceResponse`](Vonage%20JWT.Type.CapabilityVoiceResponse.md)

Voice related configuration.

### keys

> **keys**: `object`

Keys associated with the application.

### keys.public\_key?

> `optional` **public\_key**: `string`

The public key for the application.

### privacy

> **privacy**: `object`

Privacy configuration for the application.

### privacy.improve\_ai?

> `optional` **improve\_ai**: `boolean`

If set to true, Vonage may store and use your content and data for the
improvement of Vonage's AI-based services and technologies.

## Source

[applications/lib/types/Response/ApplicationResponse.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/Response/ApplicationResponse.ts#L21)
