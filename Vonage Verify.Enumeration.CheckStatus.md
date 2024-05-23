[**Vonage Verify**](Vonage%20Verify/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify](Vonage%20Verify/README.md) / CheckStatus

# Enumeration: CheckStatus

Enum representing the status of a verification check.

## Enumeration Members

### BARRED\_API\_KEY

> **BARRED\_API\_KEY**: `"8"`

The API key used in the verification request is barred.

#### Source

[verify/lib/enums/CheckStatus.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/CheckStatus.ts#L43)

***

### CODE\_MISMATCH

> **CODE\_MISMATCH**: `"16"`

Code mismatch in the verification request.

#### Source

[verify/lib/enums/CheckStatus.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/CheckStatus.ts#L63)

***

### CONCURRENT\_VERIFICATIONS

> **CONCURRENT\_VERIFICATIONS**: `"10"`

Concurrent verifications not allowed.

#### Source

[verify/lib/enums/CheckStatus.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/CheckStatus.ts#L53)

***

### DELIVERY\_FAILED

> **DELIVERY\_FAILED**: `"19"`

Delivery of the verification failed.

#### Source

[verify/lib/enums/CheckStatus.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/CheckStatus.ts#L73)

***

### FAILED\_TO\_PROCESS

> **FAILED\_TO\_PROCESS**: `"6"`

Failed to process the verification request.

#### Source

[verify/lib/enums/CheckStatus.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/CheckStatus.ts#L38)

***

### INTERNAL\_ERROR

> **INTERNAL\_ERROR**: `"5"`

An internal error occurred during the verification process.

#### Source

[verify/lib/enums/CheckStatus.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/CheckStatus.ts#L33)

***

### INVALID\_CODE

> **INVALID\_CODE**: `"17"`

Invalid verification code provided.

#### Source

[verify/lib/enums/CheckStatus.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/CheckStatus.ts#L68)

***

### INVALID\_CREDENTIALS

> **INVALID\_CREDENTIALS**: `"4"`

Invalid credentials were used in the verification request.

#### Source

[verify/lib/enums/CheckStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/CheckStatus.ts#L28)

***

### INVALID\_PARAM

> **INVALID\_PARAM**: `"3"`

An invalid parameter was provided in the verification request.

#### Source

[verify/lib/enums/CheckStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/CheckStatus.ts#L23)

***

### MISSING\_REQUIRED\_PARAM

> **MISSING\_REQUIRED\_PARAM**: `"2"`

A required parameter was missing in the verification request.

#### Source

[verify/lib/enums/CheckStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/CheckStatus.ts#L18)

***

### NON\_PERMITTED\_DESTINATION

> **NON\_PERMITTED\_DESTINATION**: `"29"`

Destination not permitted for verification.

#### Source

[verify/lib/enums/CheckStatus.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/CheckStatus.ts#L83)

***

### PARTNER\_QUOTA\_EXCEEDED

> **PARTNER\_QUOTA\_EXCEEDED**: `"9"`

Partner quota for verifications exceeded.

#### Source

[verify/lib/enums/CheckStatus.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/CheckStatus.ts#L48)

***

### PIN\_NOT\_SUPPORTED

> **PIN\_NOT\_SUPPORTED**: `"20"`

PIN not supported for verification.

#### Source

[verify/lib/enums/CheckStatus.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/CheckStatus.ts#L78)

***

### SUCCESS

> **SUCCESS**: `"0"`

The verification check was successful.

#### Source

[verify/lib/enums/CheckStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/CheckStatus.ts#L8)

***

### THROTTLED

> **THROTTLED**: `"1"`

The verification request was throttled.

#### Source

[verify/lib/enums/CheckStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/CheckStatus.ts#L13)

***

### UNSUPPORTED\_NETWORK

> **UNSUPPORTED\_NETWORK**: `"15"`

The network is not supported for verification.

#### Source

[verify/lib/enums/CheckStatus.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/enums/CheckStatus.ts#L58)
