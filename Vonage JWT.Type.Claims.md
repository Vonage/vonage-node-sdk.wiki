[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / Claims

# Type alias: Claims

> **Claims**: `object`

JWT claims.

## See

[https://developer.vonage.com/en/getting-started/concepts/authentication#claims](https://developer.vonage.com/en/getting-started/concepts/authentication#claims)

## Type declaration

### acl?

> `optional` **acl**: [`ACL`](Vonage%20JWT.Type.ACL.md)

Access Control List claim, provides access control information.

### application\_id?

> `optional` **application\_id**: `string`

Application ID claim, identifies the application that is the subject of
the JWT.

### exp?

> `optional` **exp**: `number`

Expiration time of the JWT.

### iat?

> `optional` **iat**: `number`

Issued At claim, identifies the time at which the JWT was issued.

### jti?

> `optional` **jti**: `string`

JWT ID claim, provides a unique identifier for the JWT.

### nbf?

> `optional` **nbf**: `number`

Not Before claim, identifies the time before which the JWT must not be
accepted for processing.

### sub?

> `optional` **sub**: `string`

Subject claim, identifies the principal that is the subject of the JWT.

## Source

[packages/jwt/lib/types/claims.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/jwt/lib/types/claims.ts#L8)
