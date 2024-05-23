[**Vonage Accounts**](Vonage%20Accounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Accounts](Vonage%20Accounts/README.md) / AccountCallbacks

# Type alias: AccountCallbacks

> **AccountCallbacks**: `object`

Represents the callbacks associated with an account.

## Type declaration

### drCallBackUrl?

> `optional` **drCallBackUrl**: `string`

The webhook URL that Vonage makes a request to when a
delivery receipt is available for an SMS sent by one of your Vonage numbers.

#### Remarks

Send an empty string to unset this value.

### moCallBackUrl?

> `optional` **moCallBackUrl**: `string`

The default webhook URL for inbound SMS. If an SMS is received at a Vonage
number that does not have its own inboud SMS webhook configured, Vonage
makes a request here.

#### Remarks

Send an empty string to unset this value.

## Source

[accounts/lib/types/AccountCallbacks.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/accounts/lib/types/AccountCallbacks.ts#L4)
