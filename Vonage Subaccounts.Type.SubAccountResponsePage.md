[**Vonage Subaccounts**](Vonage%20Subaccounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Subaccounts](Vonage%20Subaccounts/README.md) / SubAccountResponsePage

# Type alias: SubAccountResponsePage

> **SubAccountResponsePage**: `object` & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

Type definition for the response representing a page of subaccounts, which
includes properties such as `total_balance`, `total_credit_limit`,
`_embedded` with `primary_account`, `subaccounts`, and APILinks.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### \_embedded

> **\_embedded**: `object`

An object containing the primary account information and an array of `subaccounts`.

### \_embedded.primary\_account

> **primary\_account**: [`AccountResponse`](Vonage%20Subaccounts.Type.AccountResponse.md)

### \_embedded.subaccounts

> **subaccounts**: [`SubAccountResponse`](Vonage%20Subaccounts.Type.SubAccountResponse.md)[]

### total\_balance

> **total\_balance**: `number`

The total balance of the subaccounts.

### total\_credit\_limit

> **total\_credit\_limit**: `number`

The total credit limit of the subaccounts.

## Source

[subaccounts/lib/types/responses/subAccountResponsePage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/types/responses/subAccountResponsePage.ts#L14)
