[**Vonage Meetings**](Vonage%20Meetings/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Meetings](Vonage%20Meetings/README.md) / UrlResponse

# Type alias: UrlResponse

> **UrlResponse**: `object`

Represents a response containing URL and associated fields for an image.

## Remarks

Uploading a theme requires fetching a singed URL form AWS. The SDK handles
this process for you so there should be no need to use the type. It is included
for convenience.

## Type declaration

### fields

> **fields**: `object`

Fields related to the image URL.

### fields.Content-Type

> **Content-Type**: `"image/png"`

The content type of the image, typically 'image/png'.

### fields.Policy

> **Policy**: `string`

The policy associated with image access.

### fields.X-Amz-Algorithm

> **X-Amz-Algorithm**: `string`

The AWS S3 algorithm used for access.

### fields.X-Amz-Credential

> **X-Amz-Credential**: `string`

The AWS S3 credential for access.

### fields.X-Amz-Date

> **X-Amz-Date**: `string`

The date associated with the image access.

### fields.X-Amz-Security-Token

> **X-Amz-Security-Token**: `string`

The security token for AWS access.

### fields.X-Amz-Signature

> **X-Amz-Signature**: `string`

The AWS S3 signature for image access.

### fields.bucket

> **bucket**: `string`

The bucket where the image is stored.

### fields.key

> **key**: `string`

The key associated with the image.

### fields.logoType

> **logoType**: [`LogoType`](Vonage%20Meetings.Enumeration.LogoType.md)

The logo type of the image.

### url

> **url**: `string`

The URL for the image.

## Source

[meetings/lib/types/response/urlResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/response/urlResponse.ts#L11)
