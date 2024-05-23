[**Vonage Auth**](Vonage%20Auth/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Auth](Vonage%20Auth/README.md) / AuthInterface

# Interface: AuthInterface

Interface defining the methods for handling various authentication
mechanisms and parameter generation.

## Extends

- [`AuthParams`](Vonage%20Auth.Type.AuthParams.md)

## Properties

### apiKey?

> `optional` **apiKey**: `null` \| `string`

The API key used to authenticate requests. It may be omitted if using JWT
or signature authentication. This value can be found in your Vonage
Developer Dashboard.

#### Inherited from

`AuthParams.apiKey`

#### Source

[packages/auth/lib/types/AuthParams.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/types/AuthParams.ts#L13)

***

### apiSecret?

> `optional` **apiSecret**: `null` \| `string`

The API secret used to authenticate requests. It may be omitted if using
JWT or signature authentication. This value can be found in your Vonage
Developer Dashboard.

#### Inherited from

`AuthParams.apiSecret`

#### Source

[packages/auth/lib/types/AuthParams.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/types/AuthParams.ts#L20)

***

### applicationId?

> `optional` **applicationId**: `null` \| `string`

The application ID used in conjunction with the private key for JWT
authentication. It may be omitted if using API key/secret or signature
authentication. This value can be found in your Vonage Developer Dashboard.

#### Inherited from

`AuthParams.applicationId`

#### Source

[packages/auth/lib/types/AuthParams.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/types/AuthParams.ts#L36)

***

### jwtOptions?

> `optional` **jwtOptions**: [`GeneratorOptions`](Vonage%20JWT.Type.GeneratorOptions.md)

Options for generating JWTs, including the JWT issuer (application ID)
and subject (user ID).

#### Inherited from

`AuthParams.jwtOptions`

#### Source

[packages/auth/lib/types/AuthParams.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/types/AuthParams.ts#L49)

***

### privateKey?

> `optional` **privateKey**: `null` \| `string` \| `Buffer`

The private key used for JWT authentication. It can be provided as a string
(read from a file) or as a Buffer (opened directly from a file). This key
is downloaded when you create an application in your Vonage Developer
Dashboard and may be omitted if using API key/secret or signature
authentication.

#### Inherited from

`AuthParams.privateKey`

#### Source

[packages/auth/lib/types/AuthParams.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/types/AuthParams.ts#L29)

***

### signature?

> `optional` **signature**: `null` \| [`SignedHashParams`](Vonage%20Auth.Type.SignedHashParams.md)

An object containing parameters for signature authentication, including the
secret and algorithm. It may be omitted if using API key/secret or JWT
authentication.

#### Inherited from

`AuthParams.signature`

#### Source

[packages/auth/lib/types/AuthParams.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/types/AuthParams.ts#L43)

## Methods

### createBasicHeader()

> **createBasicHeader**(): `Promise`\<`string`\>

Asynchronously generates a basic authentication header.

#### Returns

`Promise`\<`string`\>

- A promise that resolves with the
    generated basic authentication header.

#### Source

[packages/auth/lib/interfaces/AuthInterface.ts:41](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/interfaces/AuthInterface.ts#L41)

***

### createBearerHeader()

> **createBearerHeader**(): `Promise`\<`string`\>

Asynchronously generates a bearer authentication header.

#### Returns

`Promise`\<`string`\>

- A promise that resolves with the
    generated bearer authentication header.

#### Source

[packages/auth/lib/interfaces/AuthInterface.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/interfaces/AuthInterface.ts#L49)

***

### createSignatureHash()

> **createSignatureHash**\<`T`\>(`params`): `Promise`\<[`AuthSignedParams`](Vonage%20Auth.Type.AuthSignedParams.md) & `T`\>

Asynchronously generates a signature hash for authentication,
merging it with provided parameters.

#### Type parameters

• **T**

Type of the parameters to merge with.

#### Parameters

• **params**: `T`

Parameters to merge with the generated
    signature hash.

#### Returns

`Promise`\<[`AuthSignedParams`](Vonage%20Auth.Type.AuthSignedParams.md) & `T`\>

- A promise that resolves
    with the merged signature hash and parameters.

#### Source

[packages/auth/lib/interfaces/AuthInterface.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/interfaces/AuthInterface.ts#L33)

***

### getQueryParams()

> **getQueryParams**\<`T`\>(`params`?): `Promise`\<[`AuthQueryParams`](Vonage%20Auth.Type.AuthQueryParams.md) & `T`\>

Asynchronously generates query parameters for authentication,
optionally merging with provided parameters.

#### Type parameters

• **T**

Type of the additional parameters to merge with.

#### Parameters

• **params?**: `T`

Additional parameters to merge with the
    generated authentication query parameters.

#### Returns

`Promise`\<[`AuthQueryParams`](Vonage%20Auth.Type.AuthQueryParams.md) & `T`\>

- A promise that resolves
    with the merged authentication query parameters.

#### Source

[packages/auth/lib/interfaces/AuthInterface.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/interfaces/AuthInterface.ts#L21)
