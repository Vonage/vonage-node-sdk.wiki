[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / BasicResponse

# Type alias: BasicResponse

> **BasicResponse**: `object`

Type representing a basic response from a phone number lookup operation.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### country\_code

> **country\_code**: `string`

The two-character country code for the phone number.

### country\_code\_iso3

> **country\_code\_iso3**: `string`

The three-character country code for the phone number.

### country\_name

> **country\_name**: `string`

The full name of the country that the phone number is registered in.

### country\_prefix

> **country\_prefix**: `string`

The numeric prefix for the country that the phone number is registered in.

### international\_format\_number

> **international\_format\_number**: `string`

The phone number in international format.

### national\_format\_number

> **national\_format\_number**: `string`

The phone number in the format used by the country.

### request\_id

> **request\_id**: `string`

The unique identifier for the request.

### status

> **status**: `number`

The status code of the response.

### status\_message

> **status\_message**: `string`

The status message of the response.

## Source

[number-insights/lib/types/Responses/BasicResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/number-insights/lib/types/Responses/BasicResponse.ts#L8)
