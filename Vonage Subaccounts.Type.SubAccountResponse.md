[**Vonage Subaccounts**](Vonage%20Subaccounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Subaccounts](Vonage%20Subaccounts/README.md) / SubAccountResponse

# Type alias: SubAccountResponse

> **SubAccountResponse**: `object` & [`AccountResponse`](Vonage%20Subaccounts.Type.AccountResponse.md)

Type definition for the response representing a subaccount, which includes
properties such as `primary_account_api_key` and
`use_primary_account_balance`. This type combines properties from the
subaccount response with the properties of an `AccountResponse`.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### primary\_account\_api\_key

> **primary\_account\_api\_key**: `string`

The API key associated with the primary account.

### use\_primary\_account\_balance

> **use\_primary\_account\_balance**: `boolean`

Flag indicating whether to use the primary account balance (true) or not (false).

## Source

[subaccounts/lib/types/responses/subAccountResponse.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/types/responses/subAccountResponse.ts#L13)
