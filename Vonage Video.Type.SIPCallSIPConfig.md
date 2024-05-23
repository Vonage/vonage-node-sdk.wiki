[**Vonage Video**](Vonage%20Video/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Video](Vonage%20Video/README.md) / SIPCallSIPConfig

# Type alias: SIPCallSIPConfig

> **SIPCallSIPConfig**: `object`

Configuration options for a SIP call.

## Type declaration

### auth?

> `optional` **auth**: `object`

Authentication credentials for the SIP call.

### auth.password

> **password**: `string`

The password for SIP authentication.

### auth.username

> **username**: `string`

The username for SIP authentication.

### from?

> `optional` **from**: `string`

The optional "from" field for the SIP call.

### headers?

> `optional` **headers**: `object`

Custom headers to be included in the SIP call.

#### Index signature

 \[`key`: `string`\]: `string`

### observeForceMute?

> `optional` **observeForceMute**: `boolean`

Indicates whether to observe and force mute for the SIP call.

### secure?

> `optional` **secure**: `boolean`

Indicates whether the SIP call should be secure.

### uri

> **uri**: `string`

The SIP URI to initiate the call.

### video?

> `optional` **video**: `boolean`

Indicates whether video is enabled for the SIP call.

## Source

[video/lib/types/SIPCallOptions.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/types/SIPCallOptions.ts#L4)
