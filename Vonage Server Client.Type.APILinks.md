[**Vonage Server Client**](Vonage%20Server%20Client/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Server Client](Vonage%20Server%20Client/README.md) / APILinks

# Type alias: APILinks

> **APILinks**: `object`

Represents a set of links in the HAL format.

## See

[https://tools.ietf.org/html/draft-kelly-json-hal-08](https://tools.ietf.org/html/draft-kelly-json-hal-08) for more details on HAL format.

## Type declaration

### \_links?

> `optional` **\_links**: `object`

The set of links.

### \_links.first?

> `optional` **first**: [`APILink`](Vonage%20Server%20Client.Type.APILink.md)

The link for the first page of resources.

### \_links.last?

> `optional` **last**: [`APILink`](Vonage%20Server%20Client.Type.APILink.md)

The link for the last page of resources.

### \_links.next?

> `optional` **next**: [`APILink`](Vonage%20Server%20Client.Type.APILink.md)

The link for the next page of resources.

### \_links.prev?

> `optional` **prev**: [`APILink`](Vonage%20Server%20Client.Type.APILink.md)

The link for the previous page of resources.

### \_links.self

> **self**: [`APILink`](Vonage%20Server%20Client.Type.APILink.md)

The link for the current resource.

## Source

[packages/server-client/lib/types/APILinks.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/types/APILinks.ts#L9)
