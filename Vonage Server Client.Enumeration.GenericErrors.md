[**Vonage Server Client**](Vonage%20Server%20Client/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Server Client](Vonage%20Server%20Client/README.md) / GenericErrors

# Enumeration: GenericErrors

Enum representing the different types of generic error codes
that might be returned by the Vonage APIs.

## Enumeration Members

### ACCEPT\_HEADER

> **ACCEPT\_HEADER**: `"accept-header"`

The provided Accept header in the request is invalid. Invalid Accept
header provided. Most Vonage APIs only send back application/json. Check
the API documentation for the specific API you're working with for a
complete list of supported data types.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:113](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L113)

***

### ACCOUNT\_SUSPENDED

> **ACCOUNT\_SUSPENDED**: `"account-suspended"`

The account has been suspended. This account has been suspended. Contact
support@api.vonage.com for more information.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L45)

***

### APPLICATION\_SUSPENDED

> **APPLICATION\_SUSPENDED**: `"application-suspended"`

The application associated with the request has been suspended. This
application has been suspended. Re-enable the application or create a new
application to use.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:135](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L135)

***

### CONTENT\_TYPE\_HEADER

> **CONTENT\_TYPE\_HEADER**: `"content-type-header"`

The provided Content-Type header in the request is invalid. Invalid
Content-Type header provided. Most Vonage APIs only accept application/
json. Check the API documentation for the specific API you're working
with for a complete list of supported data types.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:121](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L121)

***

### FORBIDDEN

> **FORBIDDEN**: `"forbidden"`

The authenticated user does not have access to the requested resource. Your
account does not have permission to perform this action. Check that you're
using the correct credentials and that your account has this feature enabled.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L25)

***

### INVALID\_API\_KEY

> **INVALID\_API\_KEY**: `"invalid-api-key"`

The provided API key is invalid. The API key provided does not exist in
our system, or you do not have access. Modify your request to provide a
valid API key.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:64](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L64)

***

### INVALID\_ID

> **INVALID\_ID**: `"invalid-id"`

The provided ID in the request is invalid. The ID provided does not exist
in our system. Modify your request to provide a valid ID.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:91](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L91)

***

### INVALID\_IP

> **INVALID\_IP**: `"invalid-ip"`

The request originates from an unauthorized IP address. The source IP
address of the request is not in our allow list. Make a request from an
allowed IP address, or add your current IP to the list of authorized
addresses.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:79](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L79)

***

### INVALID\_JSON

> **INVALID\_JSON**: `"invalid-json"`

The provided JSON in the request body is invalid. The request body did
not contain valid JSON. Send a JSON request body, including a
Content-Type header of application/json.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L98)

***

### INVALID\_SIGNATURE

> **INVALID\_SIGNATURE**: `"invalid-signature"`

The provided signature is invalid. The signature provided did not
validate. Check your signature secret and ensure you're following the
correct signing process.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:71](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L71)

***

### JWT\_EXPIRED

> **JWT\_EXPIRED**: `"jwt-expired"`

The provided JWT has expired. The JWT provided has expired. Generate a
new JWT with an expiration date in the future.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:51](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L51)

***

### JWT\_REVOKED

> **JWT\_REVOKED**: `"jwt-revoked"`

The provided JWT has been revoked. The JWT provided has been revoked.
Generate a new JWT using your private key.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L57)

***

### LOW\_BALANCE

> **LOW\_BALANCE**: `"low-balance"`

The account has insufficient funds. This request could not be performed
due to your account balance being low. Top up your account in the Vonage
Dashboard.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L11)

***

### MULTIPLE\_AUTH\_METHODS

> **MULTIPLE\_AUTH\_METHODS**: `"multiple-auth-methods"`

Multiple authentication methods were provided in the request.
Provide exactly one authentication method.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:85](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L85)

***

### NOT\_FOUND

> **NOT\_FOUND**: `"not-found"`

The requested resource could not be found. The requested resource does not
exist, or you do not have access to it. Check both the URI that you're
requesting and your authentication credentials.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L32)

***

### UNAUTHORIZED

> **UNAUTHORIZED**: `"unauthorized"`

The provided credentials are incorrect or missing. You did not provide
correct credentials. Check your authentication credentials; they can be
found in the Vonage Dashboard.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L18)

***

### UNAVAILABLE\_LEGAL

> **UNAVAILABLE\_LEGAL**: `"unavailable-legal"`

The requested service is unavailable due to legal reasons. Vonage APIs
are unavailable in the following areas due to international sanctions:
Sudan, Syria, Crimea, North Korea, Iran, and Cuba.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:128](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L128)

***

### UNPROVISIONED

> **UNPROVISIONED**: `"unprovisioned"`

The account is not provisioned for the requested service. The credentials
provided do not have access to the requested product. Check that your API
key is correct and has been whitelisted.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L39)

***

### WRONG\_VERB

> **WRONG\_VERB**: `"wrong-verb"`

The HTTP verb used in the request is not allowed. This endpoint does not
support the HTTP verb that you requested. Read the API documentation to
see which verbs your desired endpoint supports.

#### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:105](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/GenericErrorCodes.ts#L105)
