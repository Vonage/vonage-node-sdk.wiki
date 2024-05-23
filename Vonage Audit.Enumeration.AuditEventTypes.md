[**Vonage Audit**](Vonage%20Audit/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Audit](Vonage%20Audit/README.md) / AuditEventTypes

# Enumeration: AuditEventTypes

Audit Events are generated automatically by Vonage as the user interacts with
either a Vonage API or the Vonage Dashboard. Each Audit Event object has a
type and associated metadata.

## Remarks

The list of supported event types does change from time to time. For
this reason the OPTIONS method is provided to return event types. You can
see how to return the definitive list of event types from the [https://developer.vonage.com/en/audit/code-snippets/get-event-types](https://developer.vonage.com/en/audit/code-snippets/get-event-types)

## See

Documentation [https://developer.vonage.com/en/audit/concepts/audit-events](https://developer.vonage.com/en/audit/concepts/audit-events)

## Enumeration Members

### ACCOUNT\_SECRET\_CREATE

> **ACCOUNT\_SECRET\_CREATE**: `"ACCOUNT_SECRET_CREATE"`

Secret Rotation operation.

#### Source

[audit/lib/enums.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L63)

***

### ACCOUNT\_SECRET\_DELETE

> **ACCOUNT\_SECRET\_DELETE**: `"ACCOUNT_SECRET_DELETE"`

Secret Rotation operation.

#### Source

[audit/lib/enums.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L58)

***

### ACCOUNT\_UPDATE\_SETTINGS\_API

> **ACCOUNT\_UPDATE\_SETTINGS\_API**: `"ACCOUNT_UPDATE_SETTINGS_API"`

Account Settings updated via API.

#### Source

[audit/lib/enums.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L73)

***

### ACCOUNT\_UPDATE\_SPAMMER

> **ACCOUNT\_UPDATE\_SPAMMER**: `"ACCOUNT_UPDATE_SPAMMER"`

Account Settings updated via API.

#### Source

[audit/lib/enums.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L68)

***

### APP\_CREATE

> **APP\_CREATE**: `"APP_CREATE"`

App created.

#### Source

[audit/lib/enums.ts:103](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L103)

***

### APP\_DELETE

> **APP\_DELETE**: `"APP_DELETE"`

App deleted.

#### Source

[audit/lib/enums.ts:113](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L113)

***

### APP\_DISABLE

> **APP\_DISABLE**: `"APP_DISABLE"`

App disabled.

#### Source

[audit/lib/enums.ts:118](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L118)

***

### APP\_ENABLE

> **APP\_ENABLE**: `"APP_ENABLE"`

App enabled.

#### Source

[audit/lib/enums.ts:123](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L123)

***

### APP\_UPDATE

> **APP\_UPDATE**: `"APP_UPDATE"`

App updated.

#### Source

[audit/lib/enums.ts:108](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L108)

***

### AUTORELOAD\_DISABLE

> **AUTORELOAD\_DISABLE**: `"AUTORELOAD_DISABLE"`

Automatic reload disabled.

#### Source

[audit/lib/enums.ts:148](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L148)

***

### AUTORELOAD\_ENABLE

> **AUTORELOAD\_ENABLE**: `"AUTORELOAD_ENABLE"`

Automatic reload enabled.

#### Source

[audit/lib/enums.ts:138](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L138)

***

### AUTORELOAD\_UPDATE

> **AUTORELOAD\_UPDATE**: `"AUTORELOAD_UPDATE"`

Automatic reload settings updated.

#### Source

[audit/lib/enums.ts:143](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L143)

***

### IP\_WHITELIST\_CREATE

> **IP\_WHITELIST\_CREATE**: `"IP_WHITELIST_CREATE"`

Whitelist IP added.

#### Source

[audit/lib/enums.ts:128](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L128)

***

### IP\_WHITELIST\_DELETE

> **IP\_WHITELIST\_DELETE**: `"IP_WHITELIST_DELETE"`

Whitelist IP deleted.

#### Source

[audit/lib/enums.ts:133](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L133)

***

### NUMBER\_ASSIGN

> **NUMBER\_ASSIGN**: `"NUMBER_ASSIGN"`

Number assigned.

#### Source

[audit/lib/enums.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L78)

***

### NUMBER\_LINKED

> **NUMBER\_LINKED**: `"NUMBER_LINKED"`

Number linked to Vonage application.

#### Source

[audit/lib/enums.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L93)

***

### NUMBER\_RELEASE

> **NUMBER\_RELEASE**: `"NUMBER_RELEASE"`

Number released.

#### Source

[audit/lib/enums.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L88)

***

### NUMBER\_UNLINKED

> **NUMBER\_UNLINKED**: `"NUMBER_UNLINKED"`

Number unlinked from Vonage application.

#### Source

[audit/lib/enums.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L98)

***

### NUMBER\_UPDATED

> **NUMBER\_UPDATED**: `"NUMBER_UPDATED"`

Number updated.

#### Source

[audit/lib/enums.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L83)

***

### USER\_API\_KEYS\_UPDATE

> **USER\_API\_KEYS\_UPDATE**: `"USER_API_KEYS_UPDATE"`

Sub-accounts for user updated.

#### Source

[audit/lib/enums.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L53)

***

### USER\_BILLING\_UPDATE

> **USER\_BILLING\_UPDATE**: `"USER_BILLING_UPDATE"`

User billing updated.

#### Source

[audit/lib/enums.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L28)

***

### USER\_CREATE

> **USER\_CREATE**: `"USER_CREATE"`

User created.

#### Source

[audit/lib/enums.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L33)

***

### USER\_LOGIN

> **USER\_LOGIN**: `"USER_LOGIN"`

User login (Premium Support only).

#### Source

[audit/lib/enums.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L38)

***

### USER\_LOGOUT

> **USER\_LOGOUT**: `"USER_LOGOUT"`

User logout (Premium Support only).

#### Source

[audit/lib/enums.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L43)

***

### USER\_PRODUCT\_SEARCH

> **USER\_PRODUCT\_SEARCH**: `"USER_PRODUCT_SEARCH"`

Relates to searching for CDRs or logs in Dashboard.

#### Source

[audit/lib/enums.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L48)

***

### USER\_STATUS

> **USER\_STATUS**: `"USER_STATUS"`

User status updated.

#### Source

[audit/lib/enums.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L18)

***

### USER\_UPDATE

> **USER\_UPDATE**: `"USER_UPDATE"`

User updated.

#### Source

[audit/lib/enums.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/enums.ts#L23)
