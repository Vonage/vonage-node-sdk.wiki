[**Vonage Video**](Vonage%20Video/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Video](Vonage%20Video/README.md) / VideoClassParameters

# Type alias: VideoClassParameters

> **VideoClassParameters**: [`AuthParams`](Vonage%20Auth.Type.AuthParams.md) & [`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md) & `object`

Parameters required to initialize the Video class.

## Type declaration

### applicationId

> **applicationId**: `string`

The unique identifier for the application.

### auth?

> `optional` **auth**: [`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md)

Optional authentication interface to use for custom authentication.

### privateKey

> **privateKey**: `string`

The private key used for authentication.

## Source

[video/lib/parameters/VideoClassParameters.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/parameters/VideoClassParameters.ts#L8)
