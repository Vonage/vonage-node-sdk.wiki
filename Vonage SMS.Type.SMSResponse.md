[**Vonage SMS**](Vonage%20SMS/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage SMS](Vonage%20SMS/README.md) / SMSResponse

# Type alias: SMSResponse

> **SMSResponse**: `object`

Interface representing an SMS response.

Describes the structure of a response containing information about SMS messages or error messages.

## Type declaration

### message-count

> **message-count**: `number`

The count of messages included in the response.

### messages

> **messages**: [`SMSMessageResponse`](Vonage%20SMS.Type.SMSMessageResponse.md)[] \| `SMSErrorMessageResponse`[]

An array of SMS message responses or SMS error message responses.

## Source

[packages/sms/lib/types/Responses/SMSResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/types/Responses/SMSResponse.ts#L9)
