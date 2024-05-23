[**Vonage Video**](Vonage%20Video/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Video](Vonage%20Video/README.md) / ClientTokenClaims

# Type alias: ClientTokenClaims

> **ClientTokenClaims**: `object`

Interface representing claims for a client token.

## Type declaration

### acl

> **acl**: `object`

Access control list (ACL) for paths.

### acl.paths

> **paths**: `object`

Paths and associated objects in the ACL.

#### Index signature

 \[`key`: `string`\]: `object`

### connection\_data?

> `optional` **connection\_data**: `string`

Connection data associated with the token (optional).

### data?

> `optional` **data**: `string`

Additional data for the token (optional).

### exp?

> `optional` **exp**: `number`

The expiration time of the token (optional).

### initial\_layout\_class\_list

> **initial\_layout\_class\_list**: `string`

The initial layout class list.

### role

> **role**: `string`

The role of the token.

### scope

> **scope**: `string`

The scope of the token.

### session\_id

> **session\_id**: `string`

The session ID associated with the token.

### sub

> **sub**: `string`

The subject of the token.

## Source

[video/lib/types/ClientTokenClaims.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/types/ClientTokenClaims.ts#L4)
