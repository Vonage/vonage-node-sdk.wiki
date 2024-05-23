[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / GeneratorOptions

# Type alias: GeneratorOptions

> **GeneratorOptions**: `object`

Claims to pass in for the token generator.

## Index signature

 \[`key`: `string`\]: `unknown` \| `number` \| `string`

## Type declaration

### acl?

> `optional` **acl**: [`ACL`](Vonage%20JWT.Type.ACL.md)

Access control list.

### exp?

> `optional` **exp**: `number`

The time at which the JWT expires.

If set to a time less than issued_at, the token will expire in 15 minutes.

### issued\_at?

> `optional` **issued\_at**: `number`

The time at which the JWT was issued.

### jti?

> `optional` **jti**: `string`

JSON Web Token ID.

### key?

> `optional` **key**: `string`

Additional properties and values.

### notBefore?

> `optional` **notBefore**: `number`

The time before which the JWT is not yet valid.

### subject?

> `optional` **subject**: `string`

Subject of the token.

### ttl?

> `optional` **ttl**: `number`

Time to live in seconds.

## Source

[packages/jwt/lib/types/generatorOptions.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/jwt/lib/types/generatorOptions.ts#L6)
