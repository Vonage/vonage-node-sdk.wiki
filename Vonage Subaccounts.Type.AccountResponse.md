[**Vonage Subaccounts**](Vonage%20Subaccounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Subaccounts](Vonage%20Subaccounts/README.md) / AccountResponse

# Type alias: AccountResponse

> **AccountResponse**: `object` & `Omit`\<[`SubAccount`](Vonage%20Subaccounts.Type.SubAccount.md), `"apiKey"` \| `"primaryAccountApiKey"` \| `"usePrimaryAccountBalance"` \| `"createdAt"` \| `"creditLimit"`\>

Type definition for the response representing an account, which includes
properties such as `api_key`, `created_at`, `balance`, and `credit_limit`.
This type combines properties from the account response with the properties
of a subaccount (excluding specific subaccount-related properties).

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### api\_key

> **api\_key**: `string`

The API key associated with the account.

### balance

> **balance**: `number`

The balance of the account.

### created\_at

> **created\_at**: `string`

The creation date and time of the account.

### credit\_limit

> **credit\_limit**: `number`

The credit limit of the account.

## Source

[subaccounts/lib/types/responses/accountResponse.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/types/responses/accountResponse.ts#L13)
