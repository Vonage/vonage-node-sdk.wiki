[**Vonage Subaccounts**](Vonage%20Subaccounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Subaccounts](Vonage%20Subaccounts/README.md) / SubAccountCreateRequest

# Type alias: SubAccountCreateRequest

> **SubAccountCreateRequest**: `object` & `Omit`\<[`SubAccountCreateParameters`](Vonage%20Subaccounts.Type.SubAccountCreateParameters.md), `"usePrimaryAccountBalance"`\>

Type definition for the request used to create a subaccount for a primary account.
It combines the `use_primary_account_balance` property with the properties from `SubAccountCreateParameters`
while omitting the `usePrimaryAccountBalance` property.

## Type declaration

### use\_primary\_account\_balance

> **use\_primary\_account\_balance**: `boolean`

Flag indicating whether to use the primary account balance (true) or not (false).

## Source

[subaccounts/lib/types/requests/subAccountCreateRequest.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/types/requests/subAccountCreateRequest.ts#L8)
