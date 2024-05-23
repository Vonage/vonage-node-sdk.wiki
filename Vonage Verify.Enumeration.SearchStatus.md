[**Vonage Verify**](Vonage%20Verify/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify](Vonage%20Verify/README.md) / SearchStatus

# Enumeration: SearchStatus

Enum representing the status of a Verify search request.

## Enumeration Members

### CANCELLED

> **CANCELLED**: `"CANCELLED"`

The verification process was canceled by a Verify control request.

#### Source

[verify/lib/enums/SearchStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/SearchStatus.ts#L28)

***

### EXPIRED

> **EXPIRED**: `"EXPIRED"`

Your user did not enter a code before the pin_expiry time elapsed.

#### Source

[verify/lib/enums/SearchStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/SearchStatus.ts#L23)

***

### FAILED

> **FAILED**: `"FAILED"`

Your user entered an incorrect code more than three times.

#### Source

[verify/lib/enums/SearchStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/SearchStatus.ts#L18)

***

### IN\_PROGRESS

> **IN\_PROGRESS**: `"IN PROGRESS"`

The search is still in progress.

#### Source

[verify/lib/enums/SearchStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/SearchStatus.ts#L8)

***

### SUCCESS

> **SUCCESS**: `"SUCCESS"`

Your user entered a correct verification code.

#### Source

[verify/lib/enums/SearchStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/SearchStatus.ts#L13)
