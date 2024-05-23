[**Vonage Accounts**](Vonage%20Accounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Accounts](Vonage%20Accounts/README.md) / AccountUpdateResponse

# Type alias: AccountUpdateResponse

> **AccountUpdateResponse**: `object`

Represents the response structure when updating account settings.

## Remarks

Settings were updated if supplied; the details of the current settings are included in the response.

## Type declaration

### dr-callback-url

> **dr-callback-url**: `string`

The current or updated delivery receipt webhook URI.

### max-calls-per-second

> **max-calls-per-second**: `number`

The maximum number of API calls per second.

### max-inbound-request

> **max-inbound-request**: `number`

The maximum number of inbound messages per second.

### max-outbound-request

> **max-outbound-request**: `number`

The maximum number of outbound messages per second.

### mo-callback-url

> **mo-callback-url**: `string`

The current or updated inbound message webhook URI.

## Source

[accounts/lib/types/Response/AccountUpdateResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/accounts/lib/types/Response/AccountUpdateResponse.ts#L7)
