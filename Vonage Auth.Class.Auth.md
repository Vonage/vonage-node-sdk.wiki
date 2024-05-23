[**Vonage Auth**](Vonage%20Auth/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Auth](Vonage%20Auth/README.md) / Auth

# Class: Auth

Authentication class used for generating Authentication headers and query parameters.

## Remarks

This client is only available as a standalone client. It cannot be
instantiated from the server-sdk package.

## Example

Create a standard authentication object.

```ts
import { Auth } from '@vonage/auth';

const auth = new Auth({
  apiKey: VONAGE_API_KEY,
  apiSecret: VONAGE_API_SECRET,
  applicationId: VONAGE_APPLICATION_ID,
  privateKey: VONAGE_APPLICATION_PRIVATE_KEY_PATH,
});
```

## Implements

- [`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md)

## Constructors

### new Auth()

> **new Auth**(`opts`?): [`Auth`](Vonage%20Auth.Class.Auth.md)

#### Parameters

• **opts?**: [`AuthParams`](Vonage%20Auth.Type.AuthParams.md)

#### Returns

[`Auth`](Vonage%20Auth.Class.Auth.md)

#### Source

[packages/auth/lib/auth.ts:79](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/auth.ts#L79)

## Properties

### apiKey

> **apiKey**: `string`

The API key used to authenticate requests. It may be omitted if using JWT
or signature authentication. This value can be found in your Vonage
Developer Dashboard.

#### Implementation of

[`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md).[`apiKey`](Vonage%20Auth.Interface.AuthInterface.md#apikey)

#### Source

[packages/auth/lib/auth.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/auth.ts#L49)

***

### apiSecret

> **apiSecret**: `string`

The API secret used to authenticate requests. It may be omitted if using
JWT or signature authentication. This value can be found in your Vonage
Developer Dashboard.

#### Implementation of

[`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md).[`apiSecret`](Vonage%20Auth.Interface.AuthInterface.md#apisecret)

#### Source

[packages/auth/lib/auth.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/auth.ts#L54)

***

### applicationId?

> `optional` **applicationId**: `null` \| `string`

The application ID used in conjunction with the private key for JWT
authentication. It may be omitted if using API key/secret or signature
authentication. This value can be found in your Vonage Developer Dashboard.

#### Implementation of

[`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md).[`applicationId`](Vonage%20Auth.Interface.AuthInterface.md#applicationid)

#### Source

[packages/auth/lib/auth.ts:66](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/auth.ts#L66)

***

### jwtOptions

> **jwtOptions**: [`GeneratorOptions`](Vonage%20JWT.Type.GeneratorOptions.md)

Options for generating JWTs, including the JWT issuer (application ID)
and subject (user ID).

#### Implementation of

[`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md).[`jwtOptions`](Vonage%20Auth.Interface.AuthInterface.md#jwtoptions)

#### Source

[packages/auth/lib/auth.ts:77](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/auth.ts#L77)

***

### privateKey?

> `optional` **privateKey**: `null` \| `string`

The private key used for JWT authentication. It can be provided as a string
(read from a file) or as a Buffer (opened directly from a file). This key
is downloaded when you create an application in your Vonage Developer
Dashboard and may be omitted if using API key/secret or signature
authentication.

#### Implementation of

[`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md).[`privateKey`](Vonage%20Auth.Interface.AuthInterface.md#privatekey)

#### Source

[packages/auth/lib/auth.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/auth.ts#L60)

***

### signature?

> `optional` **signature**: `null` \| [`SignedHashParams`](Vonage%20Auth.Type.SignedHashParams.md)

An object containing parameters for signature authentication, including the
secret and algorithm. It may be omitted if using API key/secret or JWT
authentication.

#### Implementation of

[`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md).[`signature`](Vonage%20Auth.Interface.AuthInterface.md#signature)

#### Source

[packages/auth/lib/auth.ts:72](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/auth.ts#L72)

## Methods

### createBasicHeader()

> **createBasicHeader**(): `Promise`\<`string`\>

Generates a basic authentication header.

#### Returns

`Promise`\<`string`\>

- A promise that resolves with the
    generated basic authentication header.

#### Implementation of

[`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md).[`createBasicHeader`](Vonage%20Auth.Interface.AuthInterface.md#createbasicheader)

#### Throws

- Thrown when the API key is missing.

#### Throws

- Thrown when the API secret is missing.

#### Throws

- Thrown when the API key is not a valid string.

#### Throws

- Thrown when the API secret is not a valid string.

#### Example

Generate a basic authentication headers

```ts
const basicAuthHeader = await auth.createBasicHeader();
```

#### Source

[packages/auth/lib/auth.ts:174](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/auth.ts#L174)

***

### createBearerHeader()

> **createBearerHeader**(): `Promise`\<`string`\>

Generates a bearer authentication header.

#### Returns

`Promise`\<`string`\>

- A promise that resolves with the
    generated bearer authentication header.

#### Implementation of

[`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md).[`createBearerHeader`](Vonage%20Auth.Interface.AuthInterface.md#createbearerheader)

#### Example

Generate a bearer authentication headers

```ts
const bearerAuthHeader = await auth.createBearerHeader();
```

#### Source

[packages/auth/lib/auth.ts:209](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/auth.ts#L209)

***

### createSignatureHash()

> **createSignatureHash**\<`T`\>(`params`): `Promise`\<[`AuthSignedParams`](Vonage%20Auth.Type.AuthSignedParams.md) & `T`\>

Generates a signature hash for authentication, merging it with
provided parameters.

#### Type parameters

• **T**

Type of the parameters to merge with.

#### Parameters

• **params**: [`AuthSignedParams`](Vonage%20Auth.Type.AuthSignedParams.md) & `T`

Parameters to merge with the generated
    signature hash.

#### Returns

`Promise`\<[`AuthSignedParams`](Vonage%20Auth.Type.AuthSignedParams.md) & `T`\>

- A promise that resolves
    with the merged signature hash and parameters.

#### Implementation of

[`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md).[`createSignatureHash`](Vonage%20Auth.Interface.AuthInterface.md#createsignaturehash)

#### Throws

- Thrown when the API key is missing.

#### Throws

- Thrown when the API key is not a valid string.

#### Throws

- Thrown when the signature algorithm is missing.

#### Throws

- Thrown when the API secret is missing.

#### Throws

- Thrown when the API secret is not a valid string.

#### Throws

- Thrown when an invalid signature algorithm is provided.

#### Example

Generate a signature hash

```ts
const signatureHash = await auth.createSignatureHash({
  to: '15555555555',
  from: '15555555556',
  text: 'Hello from Vonage SMS API',
  timestamp: '1516878400',
  sig: 'a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6',
});
```

#### Source

[packages/auth/lib/auth.ts:248](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/auth.ts#L248)

***

### getQueryParams()

> **getQueryParams**\<`T`\>(`params`?): `Promise`\<[`AuthQueryParams`](Vonage%20Auth.Type.AuthQueryParams.md) & `T`\>

Generates query parameters for authentication, optionally merging with
provided parameters.

#### Type parameters

• **T**

#### Parameters

• **params?**: [`AuthQueryParams`](Vonage%20Auth.Type.AuthQueryParams.md) & `T`

Additional parameters to merge with the
    generated authentication query parameters.

#### Returns

`Promise`\<[`AuthQueryParams`](Vonage%20Auth.Type.AuthQueryParams.md) & `T`\>

- A promise that resolves
    with the merged authentication query parameters.

#### Implementation of

[`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md).[`getQueryParams`](Vonage%20Auth.Interface.AuthInterface.md#getqueryparams)

#### Throws

- Thrown when the API key is missing.

#### Throws

- Thrown when the API secret is missing.

#### Throws

- Thrown when the API key is not a valid string.

#### Throws

- Thrown when the API secret is not a valid string.

#### Examples

Generate query parameters

```ts
const queryParams = await auth.getQueryParams();
```

Generate query parameters and merge with additional Parameters

```ts
const queryParams = await auth.getQueryParams({
  to: '15555555555',
  from: '15555555556',
  text: 'Hello from Vonage SMS API'
});
```

#### Source

[packages/auth/lib/auth.ts:130](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/auth.ts#L130)
