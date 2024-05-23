[**Vonage Subaccounts**](Vonage%20Subaccounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Subaccounts](Vonage%20Subaccounts/README.md) / SubAccount

# Type alias: SubAccount

> **SubAccount**: `object` & [`Account`](Vonage%20Subaccounts.Type.Account.md)

Type definition representing a subaccount, which includes properties such
as `primaryAccountApiKey` and `usePrimaryAccountBalance`, in addition to
properties from the `Account` type.

## Type declaration

### primaryAccountApiKey

> **primaryAccountApiKey**: `string`

The API key associated with the primary account.

### usePrimaryAccountBalance

> **usePrimaryAccountBalance**: `boolean`

Flag indicating whether to use the primary account balance (true) or not (false).

## Source

[subaccounts/lib/types/subAccount.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/types/subAccount.ts#L8)
