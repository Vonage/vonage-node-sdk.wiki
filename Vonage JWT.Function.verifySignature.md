[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / verifySignature

# Function: verifySignature()

> **verifySignature**(`jwt`, `privateKey`): `boolean`

Verifies a JWT token

## Parameters

• **jwt**: `string`

The JSON Web Token to verify.

• **privateKey**: `string` \| `Buffer`

The private key used to verify the JWT
 signature.

## Returns

`boolean`

Returns true if the JWT signature is verified successfully,
 otherwise returns false.

## Function

## Throws

Throws an error if the private key is
 missing.

## Throws

Throws an error if the private key is not
 a string or buffer.

## Example

Validate a JWT token

```js
const privateKey = fs.readFileSync('./private.key');
if (verifySignature(token, privateKey)) {
  console.log('JWT signature verified.');
} else {
  console.log('JWT signature verification failed.');
}
```

## Source

[packages/jwt/lib/verifySignature.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/jwt/lib/verifySignature.ts#L34)
