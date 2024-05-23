[**Vonage Users**](Vonage%20Users/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Users](Vonage%20Users/README.md) / UserListParameters

# Type alias: UserListParameters

> **UserListParameters**: `object`

Parameters for listing users.

## Type declaration

### cursor?

> `optional` **cursor**: `string`

The cursor to start returning results from. You are not expected to provide this manually,
but to follow the URL provided in _links.next.href or _links.prev.href in the response which contains a cursor
value.

### name?

> `optional` **name**: `string`

Unique name for a user. Example: 'my_user_name'.

### order?

> `optional` **order**: [`SortOrder`](Vonage%20Users.Enumeration.SortOrder.md)

The sorting order for the records. Must be one of: 'ASC' (Ascending) or 'DESC' (Descending).

### pageSize?

> `optional` **pageSize**: `number`

The number of records to return in the response. Minimum: 1, Maximum: 100, Default: 10.
Example: 10

## Source

[users/lib/types/parameters/userListParameters.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/users/lib/types/parameters/userListParameters.ts#L6)
