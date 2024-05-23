[**Vonage Verify v2**](Vonage%20Verify%20v2/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify v2](Vonage%20Verify%20v2/README.md) / SilentAuthCallback

# Type alias: SilentAuthCallback

> **SilentAuthCallback**: `object`

Represents a callback received for Silent Authentication.

## Type declaration

### action

> **action**: `object`

Information about the action in the Silent Authentication event.

### action.check\_url

> **check\_url**: `string`

The URL for Silent Authentication Verify workflow completion.

### action.type

> **type**: `"check"`

The type of action, which is 'check' for Silent Authentication.

### channel

> **channel**: [`SILENT_AUTH`](Vonage%20Verify%20v2.Enumeration.SilentAuthChannel.md#silent_auth)

The communication channel for Silent Authentication (always 'silent_auth').

### request\_id

> **request\_id**: `string`

The ID of the Silent Authentication request associated with the callback.

### status

> **status**: [`SilenAuthStatus`](Vonage%20Verify%20v2.Enumeration.SilenAuthStatus.md)

The status of the Silent Authentication event.

### triggerd\_at

> **triggerd\_at**: `string`

The date and time when the Silent Authentication event was triggered
in ISO 8601 format.

### type

> **type**: `string`

The type of response for the Silent Authentication event.

## Source

[verify2/lib/types/silentAuthCallback.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify2/lib/types/silentAuthCallback.ts#L6)
