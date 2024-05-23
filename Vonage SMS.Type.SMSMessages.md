[**Vonage SMS**](Vonage%20SMS/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage SMS](Vonage%20SMS/README.md) / SMSMessages

# Type alias: SMSMessages

> **SMSMessages**: [`SMSResponse`](Vonage%20SMS.Type.SMSResponse.md) & `object`

Interface representing an SMS response containing multiple messages, including errors.

Extends the structure of an SMS response and includes additional properties for message count
and an array of messages, which can include both valid messages and error messages.

## Type declaration

### messageCount

> **messageCount**: `number`

The count of messages included in the response.

### messages

> **messages**: [`Message`](Vonage%20SMS.Type.Message.md) & [`ErrorMessage`](Vonage%20SMS.Type.ErrorMessage.md)[]

An array of messages, which can include both valid messages and error messages.

## Source

[packages/sms/lib/types/SMSMessages.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/types/SMSMessages.ts#L13)
