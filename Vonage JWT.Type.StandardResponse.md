[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / StandardResponse

# Type alias: StandardResponse

> **StandardResponse**: [`BasicResponse`](Vonage%20JWT.Type.BasicResponse.md) & `object`

Type representing a standard response from a phone number lookup operation.
This response includes various details such as pricing, carrier information, porting status, and caller identity.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### caller\_identity

> **caller\_identity**: [`CallerIdentityResponse`](Vonage%20JWT.Type.CallerIdentityResponse.md)

Information about the caller's identity.

### caller\_name

> **caller\_name**: `string`

Full name of the person or business who owns the phone number.

### caller\_type

> **caller\_type**: [`CallerType`](Vonage%20JWT.Enumeration.CallerType.md)

The type of caller, either "business," "consumer," or "unknown."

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

### current\_carrier

> **current\_carrier**: [`CarrierInfoResponse`](Vonage%20JWT.Type.CarrierInfoResponse.md)

Information about the current carrier of the phone number.

### first\_name

> **first\_name**: `string`

First name of the person who owns the phone number.

### international\_format\_number

> **international\_format\_number**: `string`

The phone number in international format.

### last\_name

> **last\_name**: `string`

Last name of the person who owns the phone number.

### national\_format\_number

> **national\_format\_number**: `string`

The phone number in the format used by the country.

### original\_carrier

> **original\_carrier**: [`CarrierInfoResponse`](Vonage%20JWT.Type.CarrierInfoResponse.md)

Information about the original carrier of the phone number.

### ported

> **ported**: `string`

Porting status of the phone number.

### refund\_price

> **refund\_price**: `string`

The refund amount in EUR, reflecting lookup and CNAM pricing.

### remaining\_balance

> **remaining\_balance**: `string`

Your account balance in EUR after this request.

### request\_id

> **request\_id**: `string`

The unique identifier for the request.

### request\_price

> **request\_price**: `string`

The price charged for the request in EUR.

### status

> **status**: `number`

The status code of the response.

### status\_message

> **status\_message**: `string`

The status message of the response.

## Source

[number-insights/lib/types/Responses/StandardResponse.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/number-insights/lib/types/Responses/StandardResponse.ts#L14)
