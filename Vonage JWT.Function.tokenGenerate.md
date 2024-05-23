[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / tokenGenerate

# Function: tokenGenerate()

> **tokenGenerate**(`applicationId`, `privateKey`, `opts`?): `string`

Generates a JWT token.

## Parameters

• **applicationId**: `string`

The application id.

• **privateKey**: `string` \| `Buffer`

The private key as a string or buffer.

• **opts?**: [`GeneratorOptions`](Vonage%20JWT.Type.GeneratorOptions.md)

Optional generator options.

## Returns

`string`

- Returns the signed JWT token.

## Throws

Throws an error if applicationId is missing.

## Throws

Throws an error if privateKey is missing.

## Throws

Throws an error if applicationId is not a string.

## Throws

Throws an error if privateKey is not a string or buffer.

## See

[https://developer.vonage.com/en/getting-started/concepts/authentication#json-web-tokens](https://developer.vonage.com/en/getting-started/concepts/authentication#json-web-tokens)

## Examples

Generate a JWT token with default claims.

```js
const privateKey = fs.readFileSync(__dirname + '/private.key');
const token = tokenGenerate(applicationId, privateKey);
```

Generate a JWT token with custom claims.

```js
const privateKey = fs.readFileSync(__dirname + '/private.key');
const token = tokenGenerate(applicationId, privateKey, {
  subject: 'my-subject',
  acl: {
   paths: {
     '/*/users/**': {},
     '/*/conversations/**': {},
     '/*/sessions/**': {},
   },
  },
});
```

## Source

[packages/jwt/lib/tokenGenerate.ts:87](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/jwt/lib/tokenGenerate.ts#L87)
