[**Vonage Accounts**](Vonage%20Accounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Accounts](Vonage%20Accounts/README.md) / TopUpBalanceResponse

# Type alias: TopUpBalanceResponse

> **TopUpBalanceResponse**: `object`

Represents the response structure when performing a top-up operation for account balance.

## Remarks

You can top up your account using this API when you have enabled auto-reload in the dashboard.
The amount added by the top-up operation will be the same amount as was added in the payment when
auto-reload was enabled. Your account balance is checked every 5-10 minutes and if it falls below
the threshold and auto-reload is enabled, then it will be topped up automatically. Use this endpoint
if you need to top up at times when your credit may be exhausted more quickly than the auto-reload
may occur.

## Type declaration

### error-code

> **error-code**: `string`

The code associated with any potential errors during the top-up process.

### error-code-label

> **error-code-label**: `string`

A descriptive label for the error code.

## Source

[accounts/lib/types/Response/TopUpBalanceResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/accounts/lib/types/Response/TopUpBalanceResponse.ts#L12)
