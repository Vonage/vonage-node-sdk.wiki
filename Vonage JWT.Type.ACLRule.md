[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / ACLRule

# Type alias: ACLRule

> **ACLRule**: `object`

Represents a rule for Access Control List (ACL).

## Type declaration

### filters?

> `optional` **filters**: `Record`\<`string`, `string` \| `number` \| `unknown` \| `unknown`[]\>

Filters associated with this rule for more fine-grained control.

### methods?

> `optional` **methods**: (`"POST"` \| `"PUT"` \| `"PATCH"` \| `"GET"` \| `"DELETE"`)[]

An array of HTTP methods allowed by this rule.

## Source

[packages/jwt/lib/types/acl.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/jwt/lib/types/acl.ts#L4)
