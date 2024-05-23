[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / CallerIdentityResponse

# Type alias: CallerIdentityResponse

> **CallerIdentityResponse**: `object`

Type representing the identity of a caller.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### caller\_name

> **caller\_name**: `string`

The caller's name.

### caller\_type

> **caller\_type**: [`CallerType`](Vonage%20JWT.Enumeration.CallerType.md)

The type of the caller, either "business," "consumer," or "unknown."

### first\_name

> **first\_name**: `string`

The caller's first name.

### last\_name

> **last\_name**: `string`

The caller's last name.

## Source

[number-insights/lib/types/Responses/CallerIdentityResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/number-insights/lib/types/Responses/CallerIdentityResponse.ts#L10)
