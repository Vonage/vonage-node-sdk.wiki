[**Vonage SMS**](Vonage%20SMS/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage SMS](Vonage%20SMS/README.md) / SMSStatus

# Enumeration: SMSStatus

Enumeration representing possible SMS status codes.

Defines different status codes that can be associated with SMS messages.

## Remarks

This matches SMSErrors. Since Enums can't be joined, this is here
to help check valid statuses

## Enumeration Members

### ACCOUNT\_NOT\_ENABLED

> **ACCOUNT\_NOT\_ENABLED**: `"11"`

Account Not Enabled For HTTP: Account is not provisioned for the SMS API.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L68)

***

### BARRED\_NUMBER

> **BARRED\_NUMBER**: `"7"`

Barred Number: The number you're trying to send messages to is blocklisted.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L48)

***

### INTERNAL\_ERROR

> **INTERNAL\_ERROR**: `"5"`

Internal Error: An error occurred while processing the message.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L38)

***

### INVALID\_CALLBACK\_URL

> **INVALID\_CALLBACK\_URL**: `"23"`

Invalid Callback URL: Callback URL is too long or contains illegal characters.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L93)

***

### INVALID\_CREDENTIALS

> **INVALID\_CREDENTIALS**: `"4"`

Invalid Credentials: API key and/or secret are incorrect, invalid, or disabled.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L33)

***

### INVALID\_MESSAGE

> **INVALID\_MESSAGE**: `"6"`

Invalid Message: The platform was unable to process the message.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L43)

***

### INVALID\_NETWORK\_CODE

> **INVALID\_NETWORK\_CODE**: `"22"`

Invalid Network Code: Network code is unrecognized or doesn't match the destination.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L88)

***

### INVALID\_PARAM

> **INVALID\_PARAM**: `"3"`

Invalid Parameter: The value of one or more parameters is invalid.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L28)

***

### INVALID\_SENDER\_ADDRESS

> **INVALID\_SENDER\_ADDRESS**: `"15"`

Invalid Sender Address: Using a non-authorized sender ID in the 'from' field.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L83)

***

### INVALID\_SIGNATURE

> **INVALID\_SIGNATURE**: `"14"`

Invalid Signature: The supplied signature could not be verified.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L78)

***

### MESSAGE\_TOO\_LONG

> **MESSAGE\_TOO\_LONG**: `"12"`

Message Too Long: Message length exceeds the maximum allowed.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L73)

***

### MISSING\_REQUIRED\_PARAM

> **MISSING\_REQUIRED\_PARAM**: `"2"`

Missing Required Parameter: One or more required parameters are missing.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L23)

***

### NON\_WHITELISTED\_DESTINATION

> **NON\_WHITELISTED\_DESTINATION**: `"29"`

Non-Whitelisted Destination: Vonage account is in demo mode and requires whitelisted numbers.
This error is returned if you attempt to send a message to a number that isn't in your
pre-approved destination list.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:100](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L100)

***

### NUMBER\_DEACTIVATED

> **NUMBER\_DEACTIVATED**: `"33"`

Number Deactivated: The number you're trying to send messages to is deactivated.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:110](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L110)

***

### PARTNER\_ACCOUNT\_BARRED

> **PARTNER\_ACCOUNT\_BARRED**: `"8"`

Partner Account Barred: Your Vonage account has been suspended.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L53)

***

### PARTNER\_QUOTA\_VIOLATION

> **PARTNER\_QUOTA\_VIOLATION**: `"9"`

Partner Quota Violation: Insufficient credit to send the message.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L58)

***

### SIGNATURE\_AND\_API\_SECRET\_DISALLOWED

> **SIGNATURE\_AND\_API\_SECRET\_DISALLOWED**: `"32"`

Signature And API Secret Disallowed: A signed request may not present an API secret.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:105](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L105)

***

### SUCCESS

> **SUCCESS**: `"0"`

Success: The message was sent successfully.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L13)

***

### THROTTLED

> **THROTTLED**: `"1"`

Throttled: Sending SMS faster than the account limit.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L18)

***

### TOO\_MANY\_EXISTING\_BINDS

> **TOO\_MANY\_EXISTING\_BINDS**: `"10"`

Too Many Existing Binds: Number of simultaneous connections exceeds account allocation.

#### Source

[packages/sms/lib/enums/SMSStatus.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/enums/SMSStatus.ts#L63)
