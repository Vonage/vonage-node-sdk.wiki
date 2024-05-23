[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / AsyncAdvancedResponse

# Type alias: AsyncAdvancedResponse

> **AsyncAdvancedResponse**: `object`

Type representing an asynchronous advanced response from a phone number lookup operation.
This response may include additional details about the request and its status.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### error\_text

> **error\_text**: `string`

Any error text or message associated with the response.

### number

> **number**: `string`

The phone number associated with the response.

### remaining\_balance

> **remaining\_balance**: `string`

Your account balance in EUR after this request.

### request\_id

> **request\_id**: `string`

The unique identifier for the request.

### request\_price

> **request\_price**: `string`

The amount in EUR charged to your account for this request.

### status

> **status**: `number`

The status code of the response.

## Source

[number-insights/lib/types/Responses/AsyncAdvancedResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/number-insights/lib/types/Responses/AsyncAdvancedResponse.ts#L9)
