[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / ApplicationPageResponse

# Type alias: ApplicationPageResponse

> **ApplicationPageResponse**: `object` & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

Represents the response for a paginated list of applications.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Link

https://developer.vonage.com/en/api/application.v2#listApplication

## Type declaration

### \_embedded

> **\_embedded**: `object`

An object containing a list of applications.

### \_embedded.applications

> **applications**: ([`ApplicationResponse`](Vonage%20JWT.Type.ApplicationResponse.md) \| [`Application`](Vonage%20JWT.Type.Application.md))[]

A list of applications matching your existing filters.

### applications

> **applications**: [`ApplicationResponse`](Vonage%20JWT.Type.ApplicationResponse.md)[]

A list of applications matching your existing filters.

### page

> **page**: `number`

The current page number (starts at 1).

### page\_size

> **page\_size**: `number`

The number of applications per page.

### total\_items

> **total\_items**: `number`

The total number of applications.

### total\_pages

> **total\_pages**: `number`

The total number of pages returned.

## Source

[applications/lib/types/Response/ApplicationPageResponse.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/Response/ApplicationPageResponse.ts#L14)
