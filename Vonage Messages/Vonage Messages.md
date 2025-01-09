[**Vonage Messages**](index.md)

***

[Documentation](./HOME) / Vonage Messages

# Vonage Messages

## Other

### Channels

Defined in: [messages/lib/enums/Channels.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Channels.ts#L1)

#### Enumeration Members

| Enumeration Member | Value | Defined in |
| ------ | ------ | ------ |
| <a id="messenger-11"></a> `MESSENGER` | `"messenger"` | [messages/lib/enums/Channels.ts:2](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Channels.ts#L2) |
| <a id="mms"></a> `MMS` | `"mms"` | [messages/lib/enums/Channels.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Channels.ts#L3) |
| <a id="rcs"></a> `RCS` | `"rcs"` | [messages/lib/enums/Channels.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Channels.ts#L7) |
| <a id="sms-3"></a> `SMS` | `"sms"` | [messages/lib/enums/Channels.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Channels.ts#L4) |
| <a id="viber"></a> `VIBER` | `"viber_service"` | [messages/lib/enums/Channels.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Channels.ts#L6) |
| <a id="whatsapp-2"></a> `WHATSAPP` | `"whatsapp"` | [messages/lib/enums/Channels.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Channels.ts#L5) |

***

### MessengerCategory

Defined in: [messages/lib/enums/Messenger/MessengerCategory.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerCategory.ts#L6)

Enum representing categories for Facebook Messenger messages.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="message_tag"></a> `MESSAGE_TAG` | `"message_tag"` | Represents a message tag message category. | [messages/lib/enums/Messenger/MessengerCategory.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerCategory.ts#L20) |
| <a id="response"></a> `RESPONSE` | `"response"` | Represents a response message category. | [messages/lib/enums/Messenger/MessengerCategory.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerCategory.ts#L10) |
| <a id="update"></a> `UPDATE` | `"update"` | Represents an update message category. | [messages/lib/enums/Messenger/MessengerCategory.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerCategory.ts#L15) |

***

### MessengerTags

Defined in: [messages/lib/enums/Messenger/MessengerTags.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerTags.ts#L8)

Enum representing message tags for Facebook Messenger messages.

These tags are used to categorize the purpose and relevance of the message.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="account_update"></a> `ACCOUNT_UPDATE` | `"ACCOUNT_UPDATE"` | Represents an account update message tag. | [messages/lib/enums/Messenger/MessengerTags.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerTags.ts#L22) |
| <a id="appointment_update"></a> `APPOINTMENT_UPDATE` | `"APPOINTMENT_UPDATE"` | Represents an appointment update message tag. | [messages/lib/enums/Messenger/MessengerTags.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerTags.ts#L47) |
| <a id="confirmed_event_update"></a> `CONFIRMED_EVENT_UPDATE` | `"CONFIRMED_EVENT_UPDATE"` | Represents a confirmed event update message tag. | [messages/lib/enums/Messenger/MessengerTags.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerTags.ts#L12) |
| <a id="feature_functionality_update"></a> `FEATURE_FUNCTIONALITY_UPDATE` | `"FEATURE_FUNCTIONALITY_UPDATE"` | Represents a feature functionality update message tag. | [messages/lib/enums/Messenger/MessengerTags.ts:62](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerTags.ts#L62) |
| <a id="game_event"></a> `GAME_EVENT` | `"GAME_EVENT"` | Represents a game event message tag. | [messages/lib/enums/Messenger/MessengerTags.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerTags.ts#L52) |
| <a id="human_agent"></a> `HUMAN_AGENT` | `"HUMAN_AGENT"` | Represents a message tag for human agent communication. | [messages/lib/enums/Messenger/MessengerTags.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerTags.ts#L27) |
| <a id="issue_resolution"></a> `ISSUE_RESOLUTION` | `"ISSUE_RESOLUTION"` | Represents a message tag for issue resolution. | [messages/lib/enums/Messenger/MessengerTags.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerTags.ts#L42) |
| <a id="payment_update"></a> `PAYMENT_UPDATE` | `"PAYMENT_UPDATE"` | Represents a payment update message tag. | [messages/lib/enums/Messenger/MessengerTags.ts:72](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerTags.ts#L72) |
| <a id="personal_finance_update"></a> `PERSONAL_FINANCE_UPDATE` | `"PERSONAL_FINANCE_UPDATE"` | Represents a personal finance update message tag. | [messages/lib/enums/Messenger/MessengerTags.ts:77](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerTags.ts#L77) |
| <a id="post_purchase_update"></a> `POST_PURCHASE_UPDATE` | `"POST_PURCHASE_UPDATE"` | Represents a post-purchase update message tag. | [messages/lib/enums/Messenger/MessengerTags.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerTags.ts#L17) |
| <a id="reservation_update"></a> `RESERVATION_UPDATE` | `"RESERVATION_UPDATE"` | Represents a reservation update message tag. | [messages/lib/enums/Messenger/MessengerTags.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerTags.ts#L37) |
| <a id="shipping_update"></a> `SHIPPING_UPDATE` | `"SHIPPING_UPDATE"` | Represents a shipping update message tag. | [messages/lib/enums/Messenger/MessengerTags.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerTags.ts#L32) |
| <a id="ticket_update"></a> `TICKET_UPDATE` | `"TICKET_UPDATE"` | Represents a ticket update message tag. | [messages/lib/enums/Messenger/MessengerTags.ts:67](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerTags.ts#L67) |
| <a id="transportation_update"></a> `TRANSPORTATION_UPDATE` | `"TRANSPORTATION_UPDATE"` | Represents a transportation update message tag. | [messages/lib/enums/Messenger/MessengerTags.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Messenger/MessengerTags.ts#L57) |

***

### UpdateMessageStatus

Defined in: [messages/lib/enums/UpdateMessageStatus.ts:2](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/UpdateMessageStatus.ts#L2)

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="read"></a> `READ` | `"read"` | The status to set for the message. Setting the status of an inbound WhatsApp message to read indicates to the sender of the message that the message has been read (blue ticks are shown on that message in the WhatsApp UI). The status of an outbound WhatsApp message cannot be updated via this endpoint. | [messages/lib/enums/UpdateMessageStatus.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/UpdateMessageStatus.ts#L10) |
| <a id="revoked"></a> `REVOKED` | `"revoked"` | The status to set for the message. Setting the status of an outbound RCS message to revoked revokes that message if possible. | [messages/lib/enums/UpdateMessageStatus.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/UpdateMessageStatus.ts#L17) |

***

### ViberCategory

Defined in: [messages/lib/enums/Viber/ViberCategory.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Viber/ViberCategory.ts#L8)

Enum representing message categories for Viber messages.

These categories are used to classify the type and purpose of Viber messages.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="promotion"></a> `PROMOTION` | `"promotion"` | Represents the promotion message category. | [messages/lib/enums/Viber/ViberCategory.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Viber/ViberCategory.ts#L17) |
| <a id="transaction"></a> `TRANSACTION` | `"transaction"` | Represents the transaction message category. | [messages/lib/enums/Viber/ViberCategory.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/Viber/ViberCategory.ts#L12) |

***

### WhatsAppLanguageCode

Defined in: [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L8)

Enum representing language codes for WhatsApp messages.

These language codes are used to specify the language of WhatsApp messages.

#### Enumeration Members

| Enumeration Member | Value | Defined in |
| ------ | ------ | ------ |
| <a id="afrikaans"></a> `AFRIKAANS` | `"af"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L9) |
| <a id="albanian"></a> `ALBANIAN` | `"sq"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L10) |
| <a id="arabic"></a> `ARABIC` | `"ar"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L11) |
| <a id="azerbaijani"></a> `AZERBAIJANI` | `"az"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L12) |
| <a id="bengali"></a> `BENGALI` | `"bn"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L13) |
| <a id="bulgarian"></a> `BULGARIAN` | `"bg"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L14) |
| <a id="catalan"></a> `CATALAN` | `"ca"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L15) |
| <a id="chinese_chn"></a> `CHINESE_CHN` | `"zh_CN"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L16) |
| <a id="chinese_hkg"></a> `CHINESE_HKG` | `"zh_HK"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L17) |
| <a id="chinese_tai"></a> `CHINESE_TAI` | `"zh_TW"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L18) |
| <a id="croatian"></a> `CROATIAN` | `"hr"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L19) |
| <a id="czech"></a> `CZECH` | `"cs"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L20) |
| <a id="danish"></a> `DANISH` | `"da"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L21) |
| <a id="dutch"></a> `DUTCH` | `"nl"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L22) |
| <a id="english"></a> `ENGLISH` | `"en"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L23) |
| <a id="english_uk"></a> `ENGLISH_UK` | `"en_GB"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L24) |
| <a id="english_us"></a> `ENGLISH_US` | `"en_US"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L25) |
| <a id="estonian"></a> `ESTONIAN` | `"et"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:26](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L26) |
| <a id="filipino"></a> `FILIPINO` | `"fil"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L27) |
| <a id="finnish"></a> `FINNISH` | `"fi"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L28) |
| <a id="french"></a> `FRENCH` | `"fr"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L29) |
| <a id="georgian"></a> `GEORGIAN` | `"ka"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L30) |
| <a id="german"></a> `GERMAN` | `"de"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L31) |
| <a id="greek"></a> `GREEK` | `"el"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L32) |
| <a id="gujarati"></a> `GUJARATI` | `"gu"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L33) |
| <a id="hausa"></a> `HAUSA` | `"ha"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L34) |
| <a id="hebrew"></a> `HEBREW` | `"he"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L35) |
| <a id="hindi"></a> `HINDI` | `"hi"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L36) |
| <a id="hungarian"></a> `HUNGARIAN` | `"hu"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L37) |
| <a id="indonesian"></a> `INDONESIAN` | `"id"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L38) |
| <a id="irish"></a> `IRISH` | `"ga"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L39) |
| <a id="italian"></a> `ITALIAN` | `"it"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L40) |
| <a id="japanese"></a> `JAPANESE` | `"ja"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:41](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L41) |
| <a id="kannada"></a> `KANNADA` | `"kn"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L42) |
| <a id="kazakh"></a> `KAZAKH` | `"kk"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L43) |
| <a id="kinyarwanda"></a> `KINYARWANDA` | `"rw_RW"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L44) |
| <a id="korean"></a> `KOREAN` | `"ko"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L45) |
| <a id="kyrgyz_kyrgyzstan"></a> `KYRGYZ_KYRGYZSTAN` | `"ky_KG"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:46](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L46) |
| <a id="lao"></a> `LAO` | `"lo"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L47) |
| <a id="latvian"></a> `LATVIAN` | `"lv"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L48) |
| <a id="lithuanian"></a> `LITHUANIAN` | `"lt"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L49) |
| <a id="macedonian"></a> `MACEDONIAN` | `"mk"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:50](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L50) |
| <a id="malay"></a> `MALAY` | `"ms"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:51](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L51) |
| <a id="malayalam"></a> `MALAYALAM` | `"ml"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L52) |
| <a id="marathi"></a> `MARATHI` | `"mr"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L53) |
| <a id="norwegian"></a> `NORWEGIAN` | `"nb"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L54) |
| <a id="persian"></a> `PERSIAN` | `"fa"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:55](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L55) |
| <a id="polish"></a> `POLISH` | `"pl"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:56](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L56) |
| <a id="portuguese_br"></a> `PORTUGUESE_BR` | `"pt_BR"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L57) |
| <a id="portuguese_por"></a> `PORTUGUESE_POR` | `"pt_PT"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L58) |
| <a id="punjabi"></a> `PUNJABI` | `"pa"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:59](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L59) |
| <a id="romanian"></a> `ROMANIAN` | `"ro"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L60) |
| <a id="russian"></a> `RUSSIAN` | `"ru"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L61) |
| <a id="serbian"></a> `SERBIAN` | `"sr"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:62](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L62) |
| <a id="slovak"></a> `SLOVAK` | `"sk"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L63) |
| <a id="slovenian"></a> `SLOVENIAN` | `"sl"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:64](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L64) |
| <a id="spanish"></a> `SPANISH` | `"es"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:65](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L65) |
| <a id="spanish_arg"></a> `SPANISH_ARG` | `"es_AR"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:66](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L66) |
| <a id="spanish_mex"></a> `SPANISH_MEX` | `"es_MX"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L68) |
| <a id="spanish_spa"></a> `SPANISH_SPA` | `"es_ES"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:67](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L67) |
| <a id="swahili"></a> `SWAHILI` | `"sw"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:69](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L69) |
| <a id="swedish"></a> `SWEDISH` | `"sv"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:70](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L70) |
| <a id="tamil"></a> `TAMIL` | `"ta"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:71](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L71) |
| <a id="telugu"></a> `TELUGU` | `"te"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:72](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L72) |
| <a id="thai"></a> `THAI` | `"th"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L73) |
| <a id="turkish"></a> `TURKISH` | `"tr"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:74](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L74) |
| <a id="ukrainian"></a> `UKRAINIAN` | `"uk"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:75](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L75) |
| <a id="urdu"></a> `URDU` | `"ur"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:76](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L76) |
| <a id="uzbek"></a> `UZBEK` | `"uz"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:77](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L77) |
| <a id="vietnamese"></a> `VIETNAMESE` | `"vi"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L78) |
| <a id="zulu"></a> `ZULU` | `"zu"` | [messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:79](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L79) |

***

### `abstract` AbstractAudioMessage

Defined in: [messages/lib/classes/AbstractAudioMessage.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractAudioMessage.ts#L8)

An abstract base class for audio messages.

#### Extends

- [`AbstractMessage`](./Vonage-Messages.md)

#### Extended by

- [`MMSAudio`](./Vonage-Messages.md)
- [`MessengerAudio`](./Vonage-Messages.md)
- [`WhatsAppAudio`](./Vonage-Messages.md)

#### Implements

- [`MessageParamsAudio`](./Vonage-Messages.md)

#### Constructors

##### new AbstractAudioMessage()

```ts
new AbstractAudioMessage(params): AbstractAudioMessage
```

Defined in: [messages/lib/classes/AbstractAudioMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractAudioMessage.ts#L20)

Constructs a new `AbstractAudioMessage` instance.

###### Parameters

###### params

[`MessageParamsAudio`](./Vonage-Messages.md)

The parameters for creating an audio message.

###### Returns

[`AbstractAudioMessage`](./Vonage-Messages.md)

###### Overrides

[`AbstractMessage`](./Vonage-Messages.md)

#### Properties

##### audio

```ts
audio: MessageAudioType;
```

Defined in: [messages/lib/classes/AbstractAudioMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractAudioMessage.ts#L13)

The audio message content.

###### Implementation of

```ts
MessageParamsAudio.audio
```

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
MessageParamsAudio.clientRef
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
MessageParamsAudio.from
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "audio";
```

Defined in: [messages/lib/classes/AbstractAudioMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractAudioMessage.ts#L12)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
MessageParamsAudio.to
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
MessageParamsAudio.webhookUrl
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
MessageParamsAudio.webhookVersion
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

***

### `abstract` AbstractFileMessage

Defined in: [messages/lib/classes/AbstractFileMessage.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractFileMessage.ts#L7)

An abstract base class for file messages.

#### Extends

- [`AbstractMessage`](./Vonage-Messages.md)

#### Extended by

- [`MessengerFile`](./Vonage-Messages.md)
- [`ViberFile`](./Vonage-Messages.md)
- [`WhatsAppFile`](./Vonage-Messages.md)
- [`RCSFile`](./Vonage-Messages.md)

#### Implements

- [`MessageParamsFile`](./Vonage-Messages.md)

#### Constructors

##### new AbstractFileMessage()

```ts
protected new AbstractFileMessage(params): AbstractFileMessage
```

Defined in: [messages/lib/classes/AbstractFileMessage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractFileMessage.ts#L19)

Constructs a new `AbstractFileMessage` instance.

###### Parameters

###### params

[`MessageParamsFile`](./Vonage-Messages.md)

The parameters for creating a file message.

###### Returns

[`AbstractFileMessage`](./Vonage-Messages.md)

###### Overrides

[`AbstractMessage`](./Vonage-Messages.md)

#### Properties

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
MessageParamsFile.clientRef
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### file

```ts
file: MessageFileType;
```

Defined in: [messages/lib/classes/AbstractFileMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractFileMessage.ts#L12)

The file attachment content.

###### Implementation of

```ts
MessageParamsFile.file
```

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
MessageParamsFile.from
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "file";
```

Defined in: [messages/lib/classes/AbstractFileMessage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractFileMessage.ts#L11)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
MessageParamsFile.to
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
MessageParamsFile.webhookUrl
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
MessageParamsFile.webhookVersion
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

***

### `abstract` AbstractImageMessage

Defined in: [messages/lib/classes/AbstractImageMessage.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractImageMessage.ts#L8)

An abstract base class for image messages.

#### Extends

- [`AbstractMessage`](./Vonage-Messages.md)

#### Extended by

- [`MMSImage`](./Vonage-Messages.md)
- [`MessengerImage`](./Vonage-Messages.md)
- [`ViberImage`](./Vonage-Messages.md)
- [`WhatsAppImage`](./Vonage-Messages.md)
- [`RCSImage`](./Vonage-Messages.md)

#### Implements

- [`MessageParamsImage`](./Vonage-Messages.md)

#### Constructors

##### new AbstractImageMessage()

```ts
new AbstractImageMessage(params): AbstractImageMessage
```

Defined in: [messages/lib/classes/AbstractImageMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractImageMessage.ts#L20)

Constructs a new `AbstractImageMessage` instance.

###### Parameters

###### params

[`MessageParamsImage`](./Vonage-Messages.md)

The parameters for creating an image message.

###### Returns

[`AbstractImageMessage`](./Vonage-Messages.md)

###### Overrides

[`AbstractMessage`](./Vonage-Messages.md)

#### Properties

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
MessageParamsImage.clientRef
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
MessageParamsImage.from
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### image

```ts
image: MessageImageType;
```

Defined in: [messages/lib/classes/AbstractImageMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractImageMessage.ts#L13)

The image attachment content.

###### Implementation of

```ts
MessageParamsImage.image
```

##### messageType

```ts
messageType: "image";
```

Defined in: [messages/lib/classes/AbstractImageMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractImageMessage.ts#L12)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
MessageParamsImage.to
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
MessageParamsImage.webhookUrl
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
MessageParamsImage.webhookVersion
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

***

### `abstract` AbstractMessage

Defined in: [messages/lib/classes/AbstractMessage.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L6)

An abstract base class for message objects.

#### Extended by

- [`AbstractAudioMessage`](./Vonage-Messages.md)
- [`AbstractFileMessage`](./Vonage-Messages.md)
- [`AbstractImageMessage`](./Vonage-Messages.md)
- [`AbstractTextMessage`](./Vonage-Messages.md)
- [`AbstractVcardMessage`](./Vonage-Messages.md)
- [`AbstractVideoMessage`](./Vonage-Messages.md)
- [`WhatsAppCustom`](./Vonage-Messages.md)
- [`WhatsAppSticker`](./Vonage-Messages.md)
- [`WhatsAppTemplate`](./Vonage-Messages.md)
- [`WhatsAppReaction`](./Vonage-Messages.md)
- [`RCSCustom`](./Vonage-Messages.md)

#### Implements

- [`MessageParams`](./Vonage-Messages.md)

#### Constructors

##### new AbstractMessage()

```ts
new AbstractMessage(params): AbstractMessage
```

Defined in: [messages/lib/classes/AbstractMessage.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L43)

Constructs a new `AbstractMessage` instance.

###### Parameters

###### params

[`MessageParams`](./Vonage-Messages.md)

The parameters for creating a message.

###### Returns

[`AbstractMessage`](./Vonage-Messages.md)

#### Properties

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
MessageParams.clientRef
```

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
MessageParams.from
```

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
MessageParams.to
```

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
MessageParams.webhookUrl
```

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
MessageParams.webhookVersion
```

***

### `abstract` AbstractTextMessage

Defined in: [messages/lib/classes/AbstractTextMessage.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractTextMessage.ts#L7)

An abstract base class for text message objects.

#### Extends

- [`AbstractMessage`](./Vonage-Messages.md)

#### Extended by

- [`MessengerText`](./Vonage-Messages.md)
- [`SMS`](./Vonage-Messages.md)
- [`ViberText`](./Vonage-Messages.md)
- [`WhatsAppText`](./Vonage-Messages.md)
- [`RCSText`](./Vonage-Messages.md)

#### Implements

- [`MessageParamsText`](./Vonage-Messages.md)

#### Constructors

##### new AbstractTextMessage()

```ts
new AbstractTextMessage(params): AbstractTextMessage
```

Defined in: [messages/lib/classes/AbstractTextMessage.ts:26](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractTextMessage.ts#L26)

Constructs a new `AbstractTextMessage` instance for text messages.

###### Parameters

###### params

[`MessageParamsText`](./Vonage-Messages.md)

The parameters for creating a text message.

###### Returns

[`AbstractTextMessage`](./Vonage-Messages.md)

###### Overrides

[`AbstractMessage`](./Vonage-Messages.md)

#### Properties

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
MessageParamsText.clientRef
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
MessageParamsText.from
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "text";
```

Defined in: [messages/lib/classes/AbstractTextMessage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractTextMessage.ts#L14)

The type of message, which is 'text' for text messages.

##### text

```ts
text: string;
```

Defined in: [messages/lib/classes/AbstractTextMessage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractTextMessage.ts#L19)

The text content of the message.

###### Implementation of

```ts
MessageParamsText.text
```

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
MessageParamsText.to
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
MessageParamsText.webhookUrl
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
MessageParamsText.webhookVersion
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

***

### `abstract` AbstractVcardMessage

Defined in: [messages/lib/classes/AbstractVcardMessage.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVcardMessage.ts#L8)

An abstract base class for vCard (contact card) message objects.

#### Extends

- [`AbstractMessage`](./Vonage-Messages.md)

#### Extended by

- [`MMSVcard`](./Vonage-Messages.md)

#### Implements

- [`MessageParamsVcard`](./Vonage-Messages.md)

#### Constructors

##### new AbstractVcardMessage()

```ts
new AbstractVcardMessage(params): AbstractVcardMessage
```

Defined in: [messages/lib/classes/AbstractVcardMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVcardMessage.ts#L27)

Constructs a new `AbstractVcardMessage` instance for vCard messages.

###### Parameters

###### params

[`MessageParamsVcard`](./Vonage-Messages.md)

The parameters for creating a vCard message.

###### Returns

[`AbstractVcardMessage`](./Vonage-Messages.md)

###### Overrides

[`AbstractMessage`](./Vonage-Messages.md)

#### Properties

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
MessageParamsVcard.clientRef
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
MessageParamsVcard.from
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "vcard";
```

Defined in: [messages/lib/classes/AbstractVcardMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVcardMessage.ts#L15)

The type of message, which is 'vcard' for vCard messages.

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
MessageParamsVcard.to
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### vcard

```ts
vcard: MessageVcardType;
```

Defined in: [messages/lib/classes/AbstractVcardMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVcardMessage.ts#L20)

The vCard (contact card) content of the message.

###### Implementation of

```ts
MessageParamsVcard.vcard
```

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
MessageParamsVcard.webhookUrl
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
MessageParamsVcard.webhookVersion
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

***

### `abstract` AbstractVideoMessage

Defined in: [messages/lib/classes/AbstractVideoMessage.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVideoMessage.ts#L8)

An abstract base class for video message objects.

#### Extends

- [`AbstractMessage`](./Vonage-Messages.md)

#### Extended by

- [`MMSVideo`](./Vonage-Messages.md)
- [`MessengerVideo`](./Vonage-Messages.md)
- [`ViberVideo`](./Vonage-Messages.md)
- [`WhatsAppVideo`](./Vonage-Messages.md)
- [`RCSVideo`](./Vonage-Messages.md)

#### Implements

- [`MessageParamsVideo`](./Vonage-Messages.md)

#### Constructors

##### new AbstractVideoMessage()

```ts
new AbstractVideoMessage(params): AbstractVideoMessage
```

Defined in: [messages/lib/classes/AbstractVideoMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVideoMessage.ts#L27)

Constructs a new `AbstractVideoMessage` instance for video messages.

###### Parameters

###### params

[`MessageParamsVideo`](./Vonage-Messages.md)

The parameters for creating a video message.

###### Returns

[`AbstractVideoMessage`](./Vonage-Messages.md)

###### Overrides

[`AbstractMessage`](./Vonage-Messages.md)

#### Properties

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
MessageParamsVideo.clientRef
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
MessageParamsVideo.from
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "video";
```

Defined in: [messages/lib/classes/AbstractVideoMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVideoMessage.ts#L15)

The type of message, which is 'video' for video messages.

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
MessageParamsVideo.to
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### video

```ts
video: MessageVideoType;
```

Defined in: [messages/lib/classes/AbstractVideoMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVideoMessage.ts#L20)

The video content of the message.

###### Implementation of

```ts
MessageParamsVideo.video
```

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
MessageParamsVideo.webhookUrl
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
MessageParamsVideo.webhookVersion
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

***

### Messages

Defined in: [messages/lib/messages.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/messages.ts#L47)

Client class to interact with the Messages API which enables users to manage
send messages through various channels programmatically.

#### See

[https://developer.nexmo.com/en/messages/overview](https://developer.nexmo.com/en/messages/overview)

#### Examples

Create a standalone Messages client

```ts
import { Messages } from '@vonage/messages';

const messagesClient = new Messages({
 apiKey: VONAGE_API_KEY,
 apiSecret: VONAGE_API_SECRET
});
```

Create an Messages client from the Vonage client

```ts
import { Vonage } from '@vonage/server-client';

const vonage = new Vonage({
  apiKey: VONAGE_API_KEY,
  apiSecret: VONAGE_API_SECRET
});

const messagesClient = vonage.messages;
```

#### Extends

- [`Client`](./Vonage%20Server%20Client#client)

#### Constructors

##### new Messages()

```ts
new Messages(credentials, options?): Messages
```

Defined in: server-client/dist/lib/client.d.ts:35

Creates a new instance of the Client.

###### Parameters

###### credentials

The authentication credentials or an authentication instance.

[`AuthInterface`](./Vonage%20Auth/globals.md#authinterface) | [`AuthParams`](../Vonage%20Auth#authparams)

###### options?

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

Optional configuration settings for the client.

###### Returns

[`Messages`](./Vonage-Messages.md)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`constructor`](../Vonage%20Server%20Client#constructors)

#### Methods

##### addAuthenticationToRequest()

```ts
addAuthenticationToRequest(request): Promise<VetchOptions>
```

Defined in: [messages/lib/messages.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/messages.ts#L57)

Adds authentication details to the given request based on the configured
authentication type. Handle various ways the Messages API handles auth
The Messages API handles both JWT (preferred) as well as Basic so we
cannot just set a local authType

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request to which authentication should be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

A promise that resolves to the request with added authentication.

###### Overrides

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addAuthenticationToRequest`](../Vonage%20Server%20Client#addauthenticationtorequest)

##### addBasicAuthToRequest()

```ts
protected addBasicAuthToRequest(request): Promise<VetchOptions>
```

Defined in: server-client/dist/lib/client.d.ts:71

Adds basic authentication headers to the request.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addBasicAuthToRequest`](../Vonage%20Server%20Client#addbasicauthtorequest)

##### addJWTToRequest()

```ts
protected addJWTToRequest(request): Promise<VetchOptions>
```

Defined in: server-client/dist/lib/client.d.ts:64

Adds a JWT to the request.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addJWTToRequest`](../Vonage%20Server%20Client#addjwttorequest)

##### addQueryKeySecretToRequest()

```ts
protected addQueryKeySecretToRequest(request): Promise<VetchOptions>
```

Defined in: server-client/dist/lib/client.d.ts:57

Adds API key and secret to the request.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addQueryKeySecretToRequest`](../Vonage%20Server%20Client#addquerykeysecrettorequest)

##### addQueryKeySecretToRequestBody()

```ts
protected addQueryKeySecretToRequestBody(request): Promise<VetchOptions>
```

Defined in: server-client/dist/lib/client.d.ts:50

Adds API key and secret to the request body.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addQueryKeySecretToRequestBody`](../Vonage%20Server%20Client#addquerykeysecrettorequestbody)

##### getConfig()

```ts
getConfig(): ConfigParams
```

Defined in: server-client/dist/lib/client.d.ts:36

###### Returns

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`getConfig`](../Vonage%20Server%20Client#getconfig)

##### parseResponse()

```ts
protected parseResponse<T>(request, response): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:168

Parses the response based on its content type.

###### Type Parameters

• **T**

The expected type of the parsed response data.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options.

###### response

`Response`

The raw response from the request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The parsed response.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`parseResponse`](../Vonage%20Server%20Client#parseresponse)

##### prepareBody()

```ts
protected prepareBody(request): undefined | string
```

Defined in: server-client/dist/lib/client.d.ts:158

Prepares the body for the request based on the content type.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options.

###### Returns

`undefined` \| `string`

- The prepared request body as a string or undefined.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`prepareBody`](../Vonage%20Server%20Client#preparebody)

##### prepareRequest()

```ts
protected prepareRequest(request): Promise<VetchOptions>
```

Defined in: server-client/dist/lib/client.d.ts:151

Prepares the request with necessary headers, authentication, and query parameters.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The initial request options.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The modified request options.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`prepareRequest`](../Vonage%20Server%20Client#preparerequest)

##### send()

```ts
send(message): Promise<MessageSuccess>
```

Defined in: [messages/lib/messages.ts:82](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/messages.ts#L82)

Sends a message using the Vonage API.

###### Parameters

###### message

The message to be sent.

[`AnyChannel`](./Vonage-Messages.md)

###### Returns

`Promise`\<[`MessageSuccess`](./Vonage-Messages.md)\>

A promise that resolves to a success response with a message UUID.

##### sendDeleteRequest()

```ts
sendDeleteRequest<T>(url): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:78

Sends a DELETE request to the specified URL.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the DELETE request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the DELETE request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendDeleteRequest`](../Vonage%20Server%20Client#senddeleterequest)

##### sendFormSubmitRequest()

```ts
sendFormSubmitRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:86

Sends a POST request with form data to the specified URL.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the POST request.

###### payload?

`Record`\<`string`, `undefined` \| `string`\>

Optional payload containing form data to send with the POST request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendFormSubmitRequest`](../Vonage%20Server%20Client#sendformsubmitrequest)

##### sendGetRequest()

```ts
sendGetRequest<T>(url, queryParams?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:94

Sends a GET request to the specified URL with optional query parameters.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the GET request.

###### queryParams?

Optional query parameters to append to the URL. These should be compatible with Node's URLSearchParams.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the GET request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendGetRequest`](../Vonage%20Server%20Client#sendgetrequest)

##### sendPatchRequest()

```ts
sendPatchRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:104

Sends a PATCH request to the specified URL with an optional payload.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the PATCH request.

###### payload?

Optional payload to be sent as the body of the PATCH request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the PATCH request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPatchRequest`](../Vonage%20Server%20Client#sendpatchrequest)

##### sendPostRequest()

```ts
sendPostRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:114

Sends a POST request to the specified URL with an optional payload.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the POST request.

###### payload?

Optional payload to be sent as the body of the POST request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPostRequest`](../Vonage%20Server%20Client#sendpostrequest)

##### sendPutRequest()

```ts
sendPutRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:124

Sends a PUT request to the specified URL with an optional payload.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the PUT request.

###### payload?

Optional payload to be sent as the body of the PUT request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the PUT request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPutRequest`](../Vonage%20Server%20Client#sendputrequest)

##### sendRequest()

```ts
sendRequest<T>(request): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:144

Sends a request adding necessary headers, handling authentication, and parsing the response.

###### Type Parameters

• **T**

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The options defining the request, including URL, method, headers, and data.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The parsed response from the request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendRequest`](../Vonage%20Server%20Client#sendrequest)

##### sendRequestWithData()

```ts
sendRequestWithData<T>(
   method, 
   url, 
payload?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:135

Sends a request with JSON-encoded data to the specified URL using the provided HTTP method.

###### Type Parameters

• **T**

###### Parameters

###### method

The HTTP method to be used for the request (only POST, PATCH, or PUT are acceptable).

[`POST`](./Vonage%20Vetch/globals.md#post) | [`PUT`](../Vonage%20Vetch/globals.md#put) | [`PATCH`](../Vonage%20Vetch#patch)

###### url

`string`

The URL endpoint for the request.

###### payload?

Optional payload to be sent as the body of the request, JSON-encoded.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendRequestWithData`](../Vonage%20Server%20Client#sendrequestwithdata)

##### updateMessage()

```ts
updateMessage(messageId, status): Promise<true>
```

Defined in: [messages/lib/messages.ts:131](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/messages.ts#L131)

Update the status of outbound and/or inbound messages for certain
channels. For example, you can revoke outbound messages or mark inbound
messages as read.

Please not that this endpoint is region specifc. You will need to set the
region when you create the client.

###### Parameters

###### messageId

`string`

The ID of the message to update.

###### status

`string`

The status to update the message to.

###### Returns

`Promise`\<`true`\>

A promise that resolves to true if the message was
updated successfully.

###### Example

Update the status of a WhatsApp message to "read"
```ts
const vonage = new Vonage(
  {
    applicationId: myAppId,
    privateKey: myPrivateKey
  },
  {
    apiHost: 'https://api-eu.vonage.com'
  }
)

await vonage.messages.updateMessage(messageId, UpdateMessageStatus.READ);
```

#### Properties

##### auth

```ts
protected auth: AuthInterface;
```

Defined in: server-client/dist/lib/client.d.ts:24

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`auth`](../Vonage%20Server%20Client#auth)

##### authType?

```ts
protected optional authType: AuthenticationType;
```

Defined in: server-client/dist/lib/client.d.ts:20

The type of authentication used for the client's requests.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client#authtype)

##### config

```ts
protected config: ConfigParams;
```

Defined in: server-client/dist/lib/client.d.ts:28

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`config`](../Vonage%20Server%20Client#config)

##### transformers

```ts
static transformers: object;
```

Defined in: server-client/dist/lib/client.d.ts:11

Static property containing utility transformers.

###### camelCaseObjectKeys

```ts
camelCaseObjectKeys: PartialTransformFunction;
```

###### kebabCaseObjectKeys

```ts
kebabCaseObjectKeys: PartialTransformFunction;
```

###### omit()

```ts
omit: (keys, obj) => TransformedObject;
```

###### Parameters

###### keys

`string`[]

###### obj

[`ObjectToTransform`](./Vonage%20Server%20Client#objecttotransform)

###### Returns

[`TransformedObject`](./Vonage%20Server%20Client#transformedobject)

###### snakeCaseObjectKeys

```ts
snakeCaseObjectKeys: PartialTransformFunction;
```

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`transformers`](../Vonage%20Server%20Client#transformers)

***

### MessengerAudio

Defined in: [messages/lib/classes/Messenger/MessengerAudio.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerAudio.ts#L9)

Represents an audio message for the Messenger channel.

#### Extends

- [`AbstractAudioMessage`](./Vonage-Messages.md)

#### Implements

- [`MessengerAudioParams`](./Vonage-Messages.md)

#### Constructors

##### new MessengerAudio()

```ts
new MessengerAudio(params): MessengerAudio
```

Defined in: [messages/lib/classes/Messenger/MessengerAudio.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerAudio.ts#L43)

Sends an audio message to the Facebook Messenger channel.

###### Parameters

###### params

[`MessengerAudioParams`](./Vonage-Messages.md)

The parameters for creating a Messenger audio message.

###### Returns

[`MessengerAudio`](./Vonage-Messages.md)

###### Example

```ts
import { MessengerAudio } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new MessengerAudio({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 audio: {
   url: 'https://example.com/audio.mp3',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractAudioMessage`](./Vonage-Messages.md)

#### Properties

##### audio

```ts
audio: MessageAudioType;
```

Defined in: [messages/lib/classes/AbstractAudioMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractAudioMessage.ts#L13)

The audio message content.

###### Implementation of

```ts
MessengerAudioParams.audio
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### channel

```ts
channel: "messenger";
```

Defined in: [messages/lib/classes/Messenger/MessengerAudio.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerAudio.ts#L16)

The channel for this message (always 'messenger').

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
MessengerAudioParams.clientRef
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
MessengerAudioParams.from
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "audio";
```

Defined in: [messages/lib/classes/AbstractAudioMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractAudioMessage.ts#L12)

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### messenger

```ts
messenger: MessengerType;
```

Defined in: [messages/lib/classes/Messenger/MessengerAudio.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerAudio.ts#L21)

The messenger information for this message.

###### Implementation of

```ts
MessengerAudioParams.messenger
```

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
MessengerAudioParams.to
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
MessengerAudioParams.webhookUrl
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
MessengerAudioParams.webhookVersion
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

***

### MessengerFile

Defined in: [messages/lib/classes/Messenger/MessengerFile.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerFile.ts#L9)

Represents a file message for the Messenger channel.

#### Extends

- [`AbstractFileMessage`](./Vonage-Messages.md)

#### Implements

- [`MessengerFileParams`](./Vonage-Messages.md)
- [`MessageParams`](./Vonage-Messages.md)

#### Constructors

##### new MessengerFile()

```ts
new MessengerFile(params): MessengerFile
```

Defined in: [messages/lib/classes/Messenger/MessengerFile.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerFile.ts#L45)

Sends a file message to the Facebook Messenger channel.

###### Parameters

###### params

[`MessageParams`](./Vonage-Messages.md)

The parameters for creating a Messenger file message.

###### Returns

[`MessengerFile`](./Vonage-Messages.md)

###### Example

```ts
import { MessengerFile } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new MessengerFile({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 file: {
   url: 'https://example.com/image.jpg',
   caption: 'This is an image',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractFileMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "messenger";
```

Defined in: [messages/lib/classes/Messenger/MessengerFile.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerFile.ts#L16)

The channel for this message (always 'messenger').

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
MessageParams.clientRef
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### file

```ts
file: MessageFileType;
```

Defined in: [messages/lib/classes/AbstractFileMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractFileMessage.ts#L12)

The file attachment content.

###### Implementation of

```ts
MessengerFileParams.file
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
MessageParams.from
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "file";
```

Defined in: [messages/lib/classes/AbstractFileMessage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractFileMessage.ts#L11)

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### messenger

```ts
messenger: MessengerType;
```

Defined in: [messages/lib/classes/Messenger/MessengerFile.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerFile.ts#L21)

The messenger information for this message.

###### Implementation of

```ts
MessengerFileParams.messenger
```

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
MessageParams.to
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
MessageParams.webhookUrl
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
MessageParams.webhookVersion
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

***

### MessengerImage

Defined in: [messages/lib/classes/Messenger/MessengerImage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerImage.ts#L12)

Represents an image message for the Messenger channel.

This class extends the `AbstractImageMessage` class and implements the `MessengerImageParams` interface.
It is used for sending image messages on the Messenger channel.

#### Extends

- [`AbstractImageMessage`](./Vonage-Messages.md)

#### Implements

- [`MessengerImageParams`](./Vonage-Messages.md)

#### Constructors

##### new MessengerImage()

```ts
new MessengerImage(params): MessengerImage
```

Defined in: [messages/lib/classes/Messenger/MessengerImage.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerImage.ts#L47)

Send an image message using the Facebook Messenger channel.

###### Parameters

###### params

[`MessengerImageParams`](./Vonage-Messages.md)

The parameters for the image message.

###### Returns

[`MessengerImage`](./Vonage-Messages.md)

###### Example

```ts
import { MessengerImage } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new MessengerImage({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 image: {
   url: 'https://example.com/image.jpg',
   caption: 'This is an image',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractImageMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "messenger";
```

Defined in: [messages/lib/classes/Messenger/MessengerImage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerImage.ts#L19)

The channel for sending the message, which is set to 'messenger'.

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
MessengerImageParams.clientRef
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
MessengerImageParams.from
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### image

```ts
image: MessageImageType;
```

Defined in: [messages/lib/classes/AbstractImageMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractImageMessage.ts#L13)

The image attachment content.

###### Implementation of

```ts
MessengerImageParams.image
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "image";
```

Defined in: [messages/lib/classes/AbstractImageMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractImageMessage.ts#L12)

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### messenger

```ts
messenger: MessengerType;
```

Defined in: [messages/lib/classes/Messenger/MessengerImage.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerImage.ts#L24)

Additional Messenger-specific parameters for the image message.

###### Implementation of

```ts
MessengerImageParams.messenger
```

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
MessengerImageParams.to
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
MessengerImageParams.webhookUrl
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
MessengerImageParams.webhookVersion
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

***

### MessengerText

Defined in: [messages/lib/classes/Messenger/MessengerText.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerText.ts#L9)

Represents a text message for the Messenger channel.

#### Extends

- [`AbstractTextMessage`](./Vonage-Messages.md)

#### Implements

- [`MessengerTextParams`](./Vonage-Messages.md)

#### Constructors

##### new MessengerText()

```ts
new MessengerText(params): MessengerText
```

Defined in: [messages/lib/classes/Messenger/MessengerText.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerText.ts#L42)

Sends a text message to the Facebook Messenger channel.

###### Parameters

###### params

[`MessengerTextParams`](./Vonage-Messages.md)

The parameters for creating a Messenger text message.

###### Returns

[`MessengerText`](./Vonage-Messages.md)

###### Example

```ts
import { MessengerText } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new MessengerText({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 text: 'Hello world',
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractTextMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "messenger";
```

Defined in: [messages/lib/classes/Messenger/MessengerText.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerText.ts#L16)

The channel for this message (always 'messenger').

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
MessengerTextParams.clientRef
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
MessengerTextParams.from
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "text";
```

Defined in: [messages/lib/classes/AbstractTextMessage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractTextMessage.ts#L14)

The type of message, which is 'text' for text messages.

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### messenger

```ts
messenger: MessengerType;
```

Defined in: [messages/lib/classes/Messenger/MessengerText.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerText.ts#L21)

The messenger information for this message.

###### Implementation of

```ts
MessengerTextParams.messenger
```

##### text

```ts
text: string;
```

Defined in: [messages/lib/classes/AbstractTextMessage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractTextMessage.ts#L19)

The text content of the message.

###### Implementation of

```ts
MessengerTextParams.text
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
MessengerTextParams.to
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
MessengerTextParams.webhookUrl
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
MessengerTextParams.webhookVersion
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

***

### MessengerVideo

Defined in: [messages/lib/classes/Messenger/MessengerVideo.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerVideo.ts#L9)

Represents a video message for the Messenger channel.

#### Extends

- [`AbstractVideoMessage`](./Vonage-Messages.md)

#### Implements

- [`MessengerVideoParams`](./Vonage-Messages.md)

#### Constructors

##### new MessengerVideo()

```ts
new MessengerVideo(params): MessengerVideo
```

Defined in: [messages/lib/classes/Messenger/MessengerVideo.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerVideo.ts#L44)

Send a video message using the Facebook Messenger channel.

###### Parameters

###### params

[`MessengerVideoParams`](./Vonage-Messages.md)

The parameters for creating a Messenger video message.

###### Returns

[`MessengerVideo`](./Vonage-Messages.md)

###### Example

```ts
import { MessagengerVideo } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new MessagengerVideo({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 video: {
   url: 'https://example.com/video.mp4',
   caption: 'This is a video',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractVideoMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "messenger";
```

Defined in: [messages/lib/classes/Messenger/MessengerVideo.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerVideo.ts#L16)

The channel for this message (always 'messenger').

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
MessengerVideoParams.clientRef
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
MessengerVideoParams.from
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "video";
```

Defined in: [messages/lib/classes/AbstractVideoMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVideoMessage.ts#L15)

The type of message, which is 'video' for video messages.

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### messenger

```ts
messenger: MessengerType;
```

Defined in: [messages/lib/classes/Messenger/MessengerVideo.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Messenger/MessengerVideo.ts#L21)

The messenger information for this message.

###### Implementation of

```ts
MessengerVideoParams.messenger
```

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
MessengerVideoParams.to
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### video

```ts
video: MessageVideoType;
```

Defined in: [messages/lib/classes/AbstractVideoMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVideoMessage.ts#L20)

The video content of the message.

###### Implementation of

```ts
MessengerVideoParams.video
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
MessengerVideoParams.webhookUrl
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
MessengerVideoParams.webhookVersion
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

***

### MMSAudio

Defined in: [messages/lib/classes/MMS/MMSAudio.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/MMS/MMSAudio.ts#L9)

Represents an audio message for the MMS channel.

#### Extends

- [`AbstractAudioMessage`](./Vonage-Messages.md)

#### Implements

- [`MessageParamsAudio`](./Vonage-Messages.md)

#### Constructors

##### new MMSAudio()

```ts
new MMSAudio(params): MMSAudio
```

Defined in: [messages/lib/classes/MMS/MMSAudio.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/MMS/MMSAudio.ts#L36)

Send an MMS audio message.

###### Parameters

###### params

[`MessageParamsAudio`](./Vonage-Messages.md)

The parameters for creating the audio message.

###### Returns

[`MMSAudio`](./Vonage-Messages.md)

###### Example

```ts
import { MMSAudio } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new MMSAudio({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 audio: {
   url: 'https://example.com/audio.mp3',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractAudioMessage`](./Vonage-Messages.md)

#### Properties

##### audio

```ts
audio: MessageAudioType;
```

Defined in: [messages/lib/classes/AbstractAudioMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractAudioMessage.ts#L13)

The audio message content.

###### Implementation of

```ts
MessageParamsAudio.audio
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### channel

```ts
channel: "mms";
```

Defined in: [messages/lib/classes/MMS/MMSAudio.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/MMS/MMSAudio.ts#L13)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
MessageParamsAudio.clientRef
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
MessageParamsAudio.from
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "audio";
```

Defined in: [messages/lib/classes/AbstractAudioMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractAudioMessage.ts#L12)

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
MessageParamsAudio.to
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
MessageParamsAudio.webhookUrl
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
MessageParamsAudio.webhookVersion
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

***

### MMSImage

Defined in: [messages/lib/classes/MMS/MMSImage.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/MMS/MMSImage.ts#L9)

Represents an image message for the MMS channel.

#### Extends

- [`AbstractImageMessage`](./Vonage-Messages.md)

#### Implements

- [`MessageParamsImage`](./Vonage-Messages.md)

#### Constructors

##### new MMSImage()

```ts
new MMSImage(params): MMSImage
```

Defined in: [messages/lib/classes/MMS/MMSImage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/MMS/MMSImage.ts#L36)

Send an MMS image message.

###### Parameters

###### params

[`MessageParamsImage`](./Vonage-Messages.md)

The parameters for creating the image message.

###### Returns

[`MMSImage`](./Vonage-Messages.md)

###### Example

```ts
import { MMSImage } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new MMSImage({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 image: {
   url: 'https://example.com/image.jpg',
   caption: 'This is an example image',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractImageMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "mms";
```

Defined in: [messages/lib/classes/MMS/MMSImage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/MMS/MMSImage.ts#L13)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
MessageParamsImage.clientRef
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
MessageParamsImage.from
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### image

```ts
image: MessageImageType;
```

Defined in: [messages/lib/classes/AbstractImageMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractImageMessage.ts#L13)

The image attachment content.

###### Implementation of

```ts
MessageParamsImage.image
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "image";
```

Defined in: [messages/lib/classes/AbstractImageMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractImageMessage.ts#L12)

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
MessageParamsImage.to
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
MessageParamsImage.webhookUrl
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
MessageParamsImage.webhookVersion
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

***

### MMSVcard

Defined in: [messages/lib/classes/MMS/MMSVcard.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/MMS/MMSVcard.ts#L9)

Represents a vCard message for the MMS channel.

#### Extends

- [`AbstractVcardMessage`](./Vonage-Messages.md)

#### Implements

- [`MessageParamsVcard`](./Vonage-Messages.md)

#### Constructors

##### new MMSVcard()

```ts
new MMSVcard(params): MMSVcard
```

Defined in: [messages/lib/classes/MMS/MMSVcard.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/MMS/MMSVcard.ts#L36)

Send an MMS vCard message.

###### Parameters

###### params

[`MessageParamsVcard`](./Vonage-Messages.md)

The parameters for creating the vCard message.

###### Returns

[`MMSVcard`](./Vonage-Messages.md)

###### Example

```ts
import { MMSVcard } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new MMSVcard({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 vcard: {
   url: 'https://example.com/vcard.vcf',
   caption: 'Download my contact information',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractVcardMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "mms";
```

Defined in: [messages/lib/classes/MMS/MMSVcard.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/MMS/MMSVcard.ts#L13)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
MessageParamsVcard.clientRef
```

###### Inherited from

[`AbstractVcardMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
MessageParamsVcard.from
```

###### Inherited from

[`AbstractVcardMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "vcard";
```

Defined in: [messages/lib/classes/AbstractVcardMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVcardMessage.ts#L15)

The type of message, which is 'vcard' for vCard messages.

###### Inherited from

[`AbstractVcardMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
MessageParamsVcard.to
```

###### Inherited from

[`AbstractVcardMessage`](./Vonage-Messages.md)

##### vcard

```ts
vcard: MessageVcardType;
```

Defined in: [messages/lib/classes/AbstractVcardMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVcardMessage.ts#L20)

The vCard (contact card) content of the message.

###### Implementation of

```ts
MessageParamsVcard.vcard
```

###### Inherited from

[`AbstractVcardMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
MessageParamsVcard.webhookUrl
```

###### Inherited from

[`AbstractVcardMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
MessageParamsVcard.webhookVersion
```

###### Inherited from

[`AbstractVcardMessage`](./Vonage-Messages.md)

***

### MMSVideo

Defined in: [messages/lib/classes/MMS/MMSVideo.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/MMS/MMSVideo.ts#L9)

Represents a video message for the MMS channel.

#### Extends

- [`AbstractVideoMessage`](./Vonage-Messages.md)

#### Implements

- [`MessageParamsVideo`](./Vonage-Messages.md)

#### Constructors

##### new MMSVideo()

```ts
new MMSVideo(params): MMSVideo
```

Defined in: [messages/lib/classes/MMS/MMSVideo.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/MMS/MMSVideo.ts#L35)

Send an MMS video message.

###### Parameters

###### params

[`MessageParamsVideo`](./Vonage-Messages.md)

The parameters for creating the video message.

###### Returns

[`MMSVideo`](./Vonage-Messages.md)

###### Example

```ts
import { MMSVideo } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new MMSVideo({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 video: {
   url: 'https://example.com/video.mp4',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractVideoMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "mms";
```

Defined in: [messages/lib/classes/MMS/MMSVideo.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/MMS/MMSVideo.ts#L13)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
MessageParamsVideo.clientRef
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
MessageParamsVideo.from
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "video";
```

Defined in: [messages/lib/classes/AbstractVideoMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVideoMessage.ts#L15)

The type of message, which is 'video' for video messages.

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
MessageParamsVideo.to
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### video

```ts
video: MessageVideoType;
```

Defined in: [messages/lib/classes/AbstractVideoMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVideoMessage.ts#L20)

The video content of the message.

###### Implementation of

```ts
MessageParamsVideo.video
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
MessageParamsVideo.webhookUrl
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
MessageParamsVideo.webhookVersion
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

***

### RCSCustom

Defined in: [messages/lib/classes/RCS/RCSCustom.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSCustom.ts#L10)

Represents a custom message for RCS.

#### Extends

- [`AbstractMessage`](./Vonage-Messages.md)

#### Implements

- [`RCSCustomParams`](./Vonage-Messages.md)

#### Constructors

##### new RCSCustom()

```ts
new RCSCustom(params): RCSCustom
```

Defined in: [messages/lib/classes/RCS/RCSCustom.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSCustom.ts#L54)

Sends a custom message through RCS

###### Parameters

###### params

[`RCSCustomParams`](./Vonage-Messages.md)

The parameters for creating a RCS custom message.

###### Returns

[`RCSCustom`](./Vonage-Messages.md)

###### Example

```ts
import { RCSCustom } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new RCSCustom({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 custom: {
   foo: 'bar',
 }
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: RCS = Channels.RCS;
```

Defined in: [messages/lib/classes/RCS/RCSCustom.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSCustom.ts#L14)

The channel through which the message will be sent. Always `rcs`

###### Implementation of

```ts
RCSCustomParams.channel
```

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
RCSCustomParams.clientRef
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### custom

```ts
custom: Record<string, unknown>;
```

Defined in: [messages/lib/classes/RCS/RCSCustom.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSCustom.ts#L24)

A custom payload. The schema of a custom object can vary widely.

###### Implementation of

```ts
RCSCustomParams.custom
```

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
RCSCustomParams.from
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: string = 'custom';
```

Defined in: [messages/lib/classes/RCS/RCSCustom.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSCustom.ts#L19)

The type of message. For a custom message, this will always be `custom`.

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
RCSCustomParams.to
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### ttl?

```ts
optional ttl: number;
```

Defined in: [messages/lib/classes/RCS/RCSCustom.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSCustom.ts#L32)

The duration in seconds the delivery of a message will be attempted. By
default Vonage attempts delivery for 72 hours, however the maximum effective
value depends on the operator and is typically 24 - 48 hours. We recommend
this value should be kept at its default or at least 30 minutes.

###### Implementation of

```ts
RCSCustomParams.ttl
```

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
RCSCustomParams.webhookUrl
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
RCSCustomParams.webhookVersion
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

***

### RCSFile

Defined in: [messages/lib/classes/RCS/RCSFile.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSFile.ts#L10)

Represents a file message for the RCS channel.

#### Extends

- [`AbstractFileMessage`](./Vonage-Messages.md)

#### Implements

- [`RCSFileParams`](./Vonage-Messages.md)
- [`MessageParams`](./Vonage-Messages.md)

#### Constructors

##### new RCSFile()

```ts
new RCSFile(params): RCSFile
```

Defined in: [messages/lib/classes/RCS/RCSFile.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSFile.ts#L48)

Sends a file message to the RCS channel.

###### Parameters

###### params

[`MessageParams`](./Vonage-Messages.md) & `object` & `object`

The parameters for creating a RCS file message.

###### Returns

[`RCSFile`](./Vonage-Messages.md)

###### Example

```ts
import { RCSFile } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new RCSFile({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 file: {
   url: 'https://example.com/image.pdf',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractFileMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: RCS = Channels.RCS;
```

Defined in: [messages/lib/classes/RCS/RCSFile.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSFile.ts#L17)

The channel for this message (always 'rcs').

###### Implementation of

```ts
RCSFileParams.channel
```

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
RCSFileParams.clientRef
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### file

```ts
file: MessageFileType;
```

Defined in: [messages/lib/classes/AbstractFileMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractFileMessage.ts#L12)

The file attachment content.

###### Implementation of

```ts
RCSFileParams.file
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
RCSFileParams.from
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "file";
```

Defined in: [messages/lib/classes/AbstractFileMessage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractFileMessage.ts#L11)

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
RCSFileParams.to
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### ttl?

```ts
optional ttl: number;
```

Defined in: [messages/lib/classes/RCS/RCSFile.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSFile.ts#L25)

The duration in seconds the delivery of a message will be attempted. By
default Vonage attempts delivery for 72 hours, however the maximum effective
value depends on the operator and is typically 24 - 48 hours. We recommend
this value should be kept at its default or at least 30 minutes.

###### Implementation of

```ts
RCSFileParams.ttl
```

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
RCSFileParams.webhookUrl
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
RCSFileParams.webhookVersion
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

***

### RCSImage

Defined in: [messages/lib/classes/RCS/RCSImage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSImage.ts#L10)

Represents an image message for the RCS channel.

#### Extends

- [`AbstractImageMessage`](./Vonage-Messages.md)

#### Implements

- [`RCSImageParams`](./Vonage-Messages.md)

#### Constructors

##### new RCSImage()

```ts
new RCSImage(params): RCSImage
```

Defined in: [messages/lib/classes/RCS/RCSImage.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSImage.ts#L44)

Send an RCS image message.

###### Parameters

###### params

[`RCSImageParams`](./Vonage-Messages.md)

The parameters for creating the image message.

###### Returns

[`RCSImage`](./Vonage-Messages.md)

###### Example

```ts
import { RCSImage } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new RCSImage({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 image: {
   url: 'https://example.com/image.jpg',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractImageMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: RCS = Channels.RCS;
```

Defined in: [messages/lib/classes/RCS/RCSImage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSImage.ts#L14)

The channel through which the message will be sent. Always `rcs`

###### Implementation of

```ts
RCSImageParams.channel
```

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
RCSImageParams.clientRef
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
RCSImageParams.from
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### image

```ts
image: MessageImageType;
```

Defined in: [messages/lib/classes/AbstractImageMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractImageMessage.ts#L13)

The image attachment content.

###### Implementation of

```ts
RCSImageParams.image
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "image";
```

Defined in: [messages/lib/classes/AbstractImageMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractImageMessage.ts#L12)

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
RCSImageParams.to
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### ttl?

```ts
optional ttl: number;
```

Defined in: [messages/lib/classes/RCS/RCSImage.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSImage.ts#L22)

The duration in seconds the delivery of a message will be attempted. By
default Vonage attempts delivery for 72 hours, however the maximum effective
value depends on the operator and is typically 24 - 48 hours. We recommend
this value should be kept at its default or at least 30 minutes.

###### Implementation of

```ts
RCSImageParams.ttl
```

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
RCSImageParams.webhookUrl
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
RCSImageParams.webhookVersion
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

***

### RCSText

Defined in: [messages/lib/classes/RCS/RCSText.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSText.ts#L10)

Represents a text message for the RCS channel.

#### Extends

- [`AbstractTextMessage`](./Vonage-Messages.md)

#### Implements

- [`RCSTextParams`](./Vonage-Messages.md)

#### Constructors

##### new RCSText()

```ts
new RCSText(params): RCSText
```

Defined in: [messages/lib/classes/RCS/RCSText.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSText.ts#L43)

Sends a text message through the RCS channel.

###### Parameters

###### params

[`RCSTextParams`](./Vonage-Messages.md)

The parameters for creating a RCS text message.

###### Returns

[`RCSText`](./Vonage-Messages.md)

###### Example

```ts
import { RCSText } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new RCSText({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 text: 'Hello world',
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractTextMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: RCS = Channels.RCS;
```

Defined in: [messages/lib/classes/RCS/RCSText.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSText.ts#L14)

The channel for this message (always 'rcs').

###### Implementation of

```ts
RCSTextParams.channel
```

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
RCSTextParams.clientRef
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
RCSTextParams.from
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "text";
```

Defined in: [messages/lib/classes/AbstractTextMessage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractTextMessage.ts#L14)

The type of message, which is 'text' for text messages.

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### text

```ts
text: string;
```

Defined in: [messages/lib/classes/AbstractTextMessage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractTextMessage.ts#L19)

The text content of the message.

###### Implementation of

```ts
RCSTextParams.text
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
RCSTextParams.to
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### ttl?

```ts
optional ttl: number;
```

Defined in: [messages/lib/classes/RCS/RCSText.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSText.ts#L22)

The duration in seconds the delivery of a message will be attempted. By
default Vonage attempts delivery for 72 hours, however the maximum effective
value depends on the operator and is typically 24 - 48 hours. We recommend
this value should be kept at its default or at least 30 minutes.

###### Implementation of

```ts
RCSTextParams.ttl
```

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
RCSTextParams.webhookUrl
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
RCSTextParams.webhookVersion
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

***

### RCSVideo

Defined in: [messages/lib/classes/RCS/RCSVideo.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSVideo.ts#L10)

Represents an video message for the RCS channel.

#### Extends

- [`AbstractVideoMessage`](./Vonage-Messages.md)

#### Implements

- [`RCSVideoParams`](./Vonage-Messages.md)

#### Constructors

##### new RCSVideo()

```ts
new RCSVideo(params): RCSVideo
```

Defined in: [messages/lib/classes/RCS/RCSVideo.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSVideo.ts#L45)

Send an RCS video message.

###### Parameters

###### params

[`RCSVideoParams`](./Vonage-Messages.md)

The parameters for creating the video message.

###### Returns

[`RCSVideo`](./Vonage-Messages.md)

###### Example

```ts
import { RCSVideo } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new RCSVideo({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 audio: {
   url: 'https://example.com/video.mp4',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractVideoMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: RCS;
```

Defined in: [messages/lib/classes/RCS/RCSVideo.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSVideo.ts#L14)

The channel through which the message will be sent. Always `rcs`

###### Implementation of

```ts
RCSVideoParams.channel
```

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
RCSVideoParams.clientRef
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
RCSVideoParams.from
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "video";
```

Defined in: [messages/lib/classes/AbstractVideoMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVideoMessage.ts#L15)

The type of message, which is 'video' for video messages.

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
RCSVideoParams.to
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### ttl?

```ts
optional ttl: number;
```

Defined in: [messages/lib/classes/RCS/RCSVideo.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/RCS/RCSVideo.ts#L22)

The duration in seconds the delivery of a message will be attempted. By
default Vonage attempts delivery for 72 hours, however the maximum effective
value depends on the operator and is typically 24 - 48 hours. We recommend
this value should be kept at its default or at least 30 minutes.

###### Implementation of

```ts
RCSVideoParams.ttl
```

##### video

```ts
video: MessageVideoType;
```

Defined in: [messages/lib/classes/AbstractVideoMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVideoMessage.ts#L20)

The video content of the message.

###### Implementation of

```ts
RCSVideoParams.video
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
RCSVideoParams.webhookUrl
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
RCSVideoParams.webhookVersion
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

***

### SMS

Defined in: [messages/lib/classes/SMS/SMS.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/SMS/SMS.ts#L12)

Send a text message using the SMS channel.

#### Extends

- [`AbstractTextMessage`](./Vonage-Messages.md)

#### Implements

- [`SMSParams`](./Vonage-Messages.md)

#### Constructors

##### new SMS()

```ts
new SMS(
   params, 
   to?, 
   from?, 
   clientRef?): SMS
```

Defined in: [messages/lib/classes/SMS/SMS.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/SMS/SMS.ts#L58)

Send an SMS message

###### Parameters

###### params

The message parameters or text message.

`string` | [`SMSParams`](./Vonage-Messages.md)

###### to?

`string`

The recipient's phone number.

###### from?

`string`

The sender's phone number.

###### clientRef?

`string`

The client reference for the message.

###### Returns

[`SMS`](./Vonage-Messages.md)

###### Examples

```ts
import { SMS } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new SMS({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 text: 'Hello world',
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

Send SMS with entity ID and content ID
```ts
import { SMS } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new SMS({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 text: 'Hello world',
 clientRef: 'my-personal-reference',
 sms: {
   entityId: 'MyEntityID',
   contentId: 'MyContentID'
 }
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractTextMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "sms";
```

Defined in: [messages/lib/classes/SMS/SMS.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/SMS/SMS.ts#L13)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
SMSParams.clientRef
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
SMSParams.from
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "text";
```

Defined in: [messages/lib/classes/AbstractTextMessage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractTextMessage.ts#L14)

The type of message, which is 'text' for text messages.

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### sms?

```ts
optional sms: SMSExtraParams;
```

Defined in: [messages/lib/classes/SMS/SMS.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/SMS/SMS.ts#L15)

###### Implementation of

```ts
SMSParams.sms
```

##### text

```ts
text: string;
```

Defined in: [messages/lib/classes/AbstractTextMessage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractTextMessage.ts#L19)

The text content of the message.

###### Implementation of

```ts
SMSParams.text
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
SMSParams.to
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
SMSParams.webhookUrl
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
SMSParams.webhookVersion
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

***

### ViberFile

Defined in: [messages/lib/classes/Viber/ViberFile.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Viber/ViberFile.ts#L9)

Represents a file message for the Viber Service channel.

#### Extends

- [`AbstractFileMessage`](./Vonage-Messages.md)

#### Implements

- [`ViberFileParams`](./Vonage-Messages.md)

#### Constructors

##### new ViberFile()

```ts
new ViberFile(params): ViberFile
```

Defined in: [messages/lib/classes/Viber/ViberFile.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Viber/ViberFile.ts#L38)

Send a file message using the Viber Service channel.

###### Parameters

###### params

[`ViberFileParams`](./Vonage-Messages.md)

The parameters for the ViberFile message.

###### Returns

[`ViberFile`](./Vonage-Messages.md)

###### Example

```ts
import { ViberFile } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new ViberFile({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 file: {
   url: 'https://my-host.com/my-file.pdf',
 },
 viberService: {
   action: {
     url: 'https://my-host.com/my-path',
     text: 'My button text',
   },
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractFileMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "viber_service";
```

Defined in: [messages/lib/classes/Viber/ViberFile.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Viber/ViberFile.ts#L10)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
ViberFileParams.clientRef
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### file

```ts
file: MessageFileType;
```

Defined in: [messages/lib/classes/AbstractFileMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractFileMessage.ts#L12)

The file attachment content.

###### Implementation of

```ts
ViberFileParams.file
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
ViberFileParams.from
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "file";
```

Defined in: [messages/lib/classes/AbstractFileMessage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractFileMessage.ts#L11)

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
ViberFileParams.to
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
ViberFileParams.webhookUrl
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
ViberFileParams.webhookVersion
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

***

### ViberImage

Defined in: [messages/lib/classes/Viber/ViberImage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Viber/ViberImage.ts#L10)

Represents an image message for the Viber Service channel.

#### Extends

- [`AbstractImageMessage`](./Vonage-Messages.md)

#### Implements

- [`ViberImageParams`](./Vonage-Messages.md)

#### Constructors

##### new ViberImage()

```ts
new ViberImage(params): ViberImage
```

Defined in: [messages/lib/classes/Viber/ViberImage.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Viber/ViberImage.ts#L43)

Send an image message using the Viber Service channel.

###### Parameters

###### params

[`ViberImageParams`](./Vonage-Messages.md)

The parameters for the ViberImage message.

###### Returns

[`ViberImage`](./Vonage-Messages.md)

###### Example

```ts
import { ViberImage } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new ViberImage({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 image: {
 url: 'https://my-host.com/my-image.jpg',
 },
 viberService: {
   action: {
     url: 'https://my-host.com/my-path',
     text: 'My button text',
   },
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractImageMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "viber_service";
```

Defined in: [messages/lib/classes/Viber/ViberImage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Viber/ViberImage.ts#L14)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
ViberImageParams.clientRef
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
ViberImageParams.from
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### image

```ts
image: MessageImageType;
```

Defined in: [messages/lib/classes/AbstractImageMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractImageMessage.ts#L13)

The image attachment content.

###### Implementation of

```ts
ViberImageParams.image
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "image";
```

Defined in: [messages/lib/classes/AbstractImageMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractImageMessage.ts#L12)

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
ViberImageParams.to
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### viberService

```ts
viberService: ViberActionParams;
```

Defined in: [messages/lib/classes/Viber/ViberImage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Viber/ViberImage.ts#L15)

The Viber action parameters for sending the image.

###### Implementation of

```ts
ViberImageParams.viberService
```

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
ViberImageParams.webhookUrl
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
ViberImageParams.webhookVersion
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

***

### ViberText

Defined in: [messages/lib/classes/Viber/ViberText.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Viber/ViberText.ts#L10)

Represents a text message for the Viber Service channel.

#### Extends

- [`AbstractTextMessage`](./Vonage-Messages.md)

#### Implements

- [`ViberTextParams`](./Vonage-Messages.md)

#### Constructors

##### new ViberText()

```ts
new ViberText(params): ViberText
```

Defined in: [messages/lib/classes/Viber/ViberText.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Viber/ViberText.ts#L42)

Send a text message using the Viber Service channel.

###### Parameters

###### params

[`ViberTextParams`](./Vonage-Messages.md)

The parameters for the ViberText message.

###### Returns

[`ViberText`](./Vonage-Messages.md)

###### Example

```ts
import { ViberText } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new ViberText({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 text: 'Hello world',
 viberService: {
   action: {
     url: 'https://my-host.com/my-path',
     text: 'My button text',
   },  
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractTextMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "viber_service";
```

Defined in: [messages/lib/classes/Viber/ViberText.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Viber/ViberText.ts#L14)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
ViberTextParams.clientRef
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
ViberTextParams.from
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "text";
```

Defined in: [messages/lib/classes/AbstractTextMessage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractTextMessage.ts#L14)

The type of message, which is 'text' for text messages.

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### text

```ts
text: string;
```

Defined in: [messages/lib/classes/AbstractTextMessage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractTextMessage.ts#L19)

The text content of the message.

###### Implementation of

```ts
ViberTextParams.text
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
ViberTextParams.to
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### viberService

```ts
viberService: ViberActionParams;
```

Defined in: [messages/lib/classes/Viber/ViberText.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Viber/ViberText.ts#L15)

The Viber service and action parameters for the message.

###### Implementation of

```ts
ViberTextParams.viberService
```

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
ViberTextParams.webhookUrl
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
ViberTextParams.webhookVersion
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

***

### ViberVideo

Defined in: [messages/lib/classes/Viber/ViberVideo.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Viber/ViberVideo.ts#L9)

Represents a video message for the Viber Service channel.

#### Extends

- [`AbstractVideoMessage`](./Vonage-Messages.md)

#### Implements

- [`ViberVideoParams`](./Vonage-Messages.md)

#### Constructors

##### new ViberVideo()

```ts
new ViberVideo(params): ViberVideo
```

Defined in: [messages/lib/classes/Viber/ViberVideo.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Viber/ViberVideo.ts#L43)

Send a video message using the Viber Service channel.

###### Parameters

###### params

[`ViberVideoParams`](./Vonage-Messages.md)

The parameters for the ViberVideo message.

###### Returns

[`ViberVideo`](./Vonage-Messages.md)

###### Example

```ts
import { ViberVideo } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new ViberVideo({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 text: 'Hello world',
 video: {
   url: 'https://my-host.com/my-video.mp4',
 },
 viberService: {
   action: {
     url: 'https://my-host.com/my-path',
     text: 'My button text',
   },
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractVideoMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "viber_service";
```

Defined in: [messages/lib/classes/Viber/ViberVideo.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Viber/ViberVideo.ts#L13)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
ViberVideoParams.clientRef
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
ViberVideoParams.from
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "video";
```

Defined in: [messages/lib/classes/AbstractVideoMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVideoMessage.ts#L15)

The type of message, which is 'video' for video messages.

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
ViberVideoParams.to
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### viberService

```ts
viberService: object & object & ViberService;
```

Defined in: [messages/lib/classes/Viber/ViberVideo.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/Viber/ViberVideo.ts#L14)

The Viber service, action parameters, and video message details.

###### Type declaration

###### duration

```ts
duration: string;
```

The duration of the video in seconds.

###### fileSize

```ts
fileSize: string;
```

The file size of the video in MB.

###### Type declaration

###### action

```ts
action: ViberAction;
```

The action associated with the Viber message.

###### Implementation of

```ts
ViberVideoParams.viberService
```

##### video

```ts
video: MessageVideoType;
```

Defined in: [messages/lib/classes/AbstractVideoMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVideoMessage.ts#L20)

The video content of the message.

###### Implementation of

```ts
ViberVideoParams.video
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
ViberVideoParams.webhookUrl
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
ViberVideoParams.webhookVersion
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

***

### WhatsAppAudio

Defined in: [messages/lib/classes/WhatsApp/WhatsAppAudio.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppAudio.ts#L9)

Represents an audio message for WhatsApp.

#### Extends

- [`AbstractAudioMessage`](./Vonage-Messages.md)

#### Implements

- [`WhatsAppAudioParams`](./Vonage-Messages.md)

#### Constructors

##### new WhatsAppAudio()

```ts
new WhatsAppAudio(params): WhatsAppAudio
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppAudio.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppAudio.ts#L37)

Sends an audio message to a WhatsApp user.

###### Parameters

###### params

[`WhatsAppAudioParams`](./Vonage-Messages.md)

The parameters for creating a WhatsApp audio message.

###### Returns

[`WhatsAppAudio`](./Vonage-Messages.md)

###### Example

```ts
import { WhatsAppAudio } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppAudio({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 audio: {
   url: 'https://example.com/audio.mp3',
   caption: 'This is an audio message',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractAudioMessage`](./Vonage-Messages.md)

#### Properties

##### audio

```ts
audio: MessageAudioType;
```

Defined in: [messages/lib/classes/AbstractAudioMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractAudioMessage.ts#L13)

The audio message content.

###### Implementation of

```ts
WhatsAppAudioParams.audio
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### channel

```ts
channel: "whatsapp";
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppAudio.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppAudio.ts#L13)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
WhatsAppAudioParams.clientRef
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### context?

```ts
optional context: WhatsAppContext;
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppAudio.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppAudio.ts#L15)

An optional context used for quoting/replying to a specific meesage in a
conversation. When used, the WhatsApp UI will display the new message
along with a contextual bubble that displays the quoted/replied to
message's content

###### Implementation of

```ts
WhatsAppAudioParams.context
```

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
WhatsAppAudioParams.from
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "audio";
```

Defined in: [messages/lib/classes/AbstractAudioMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractAudioMessage.ts#L12)

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
WhatsAppAudioParams.to
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
WhatsAppAudioParams.webhookUrl
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
WhatsAppAudioParams.webhookVersion
```

###### Inherited from

[`AbstractAudioMessage`](./Vonage-Messages.md)

***

### WhatsAppCustom

Defined in: [messages/lib/classes/WhatsApp/WhatsAppCustom.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppCustom.ts#L13)

Represents a custom message for WhatsApp.

#### Extends

- [`AbstractMessage`](./Vonage-Messages.md)

#### Implements

- [`WhatsAppCustomParams`](./Vonage-Messages.md)

#### Constructors

##### new WhatsAppCustom()

```ts
new WhatsAppCustom(params): WhatsAppCustom
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppCustom.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppCustom.ts#L47)

Sends a custom message to a WhatsApp user.

###### Parameters

###### params

[`WhatsAppCustomParams`](./Vonage-Messages.md)

The parameters for creating a WhatsApp custom message.

###### Returns

[`WhatsAppCustom`](./Vonage-Messages.md)

###### Example

```ts
import { WhatsAppCustom } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppCustom({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 custom: {
   type: 'template',
   template: {
     namespace: 'your-namespace',
     name: 'your-template-name',
   },
 }
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "whatsapp";
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppCustom.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppCustom.ts#L17)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
WhatsAppCustomParams.clientRef
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### context?

```ts
optional context: WhatsAppContext;
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppCustom.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppCustom.ts#L21)

An optional context used for quoting/replying to a specific meesage in a
conversation. When used, the WhatsApp UI will display the new message
along with a contextual bubble that displays the quoted/replied to
message's content

###### Implementation of

```ts
WhatsAppCustomParams.context
```

##### custom

```ts
custom: WhatsAppCustomType;
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppCustom.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppCustom.ts#L19)

The custom WhatsApp message type.

###### Implementation of

```ts
WhatsAppCustomParams.custom
```

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
WhatsAppCustomParams.from
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "custom";
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppCustom.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppCustom.ts#L18)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
WhatsAppCustomParams.to
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
WhatsAppCustomParams.webhookUrl
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
WhatsAppCustomParams.webhookVersion
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

***

### WhatsAppFile

Defined in: [messages/lib/classes/WhatsApp/WhatsAppFile.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppFile.ts#L10)

Represents a file message for WhatsApp.

#### Extends

- [`AbstractFileMessage`](./Vonage-Messages.md)

#### Implements

- [`WhatsAppFileParams`](./Vonage-Messages.md)

#### Constructors

##### new WhatsAppFile()

```ts
new WhatsAppFile(params): WhatsAppFile
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppFile.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppFile.ts#L38)

Send a WhatsApp file message.

###### Parameters

###### params

[`WhatsAppFileParams`](./Vonage-Messages.md)

The parameters for creating a WhatsApp file message.

###### Returns

[`WhatsAppFile`](./Vonage-Messages.md)

###### Example

```ts
import { WhatsAppFile } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppFile({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 file: {
   url: 'https://example.com/image.jpg',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractFileMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: Channels = Channels.WHATSAPP;
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppFile.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppFile.ts#L14)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
WhatsAppFileParams.clientRef
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### context?

```ts
optional context: WhatsAppContext;
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppFile.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppFile.ts#L16)

An optional context used for quoting/replying to a specific meesage in a
conversation. When used, the WhatsApp UI will display the new message
along with a contextual bubble that displays the quoted/replied to
message's content

###### Implementation of

```ts
WhatsAppFileParams.context
```

##### file

```ts
file: MessageFileType;
```

Defined in: [messages/lib/classes/AbstractFileMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractFileMessage.ts#L12)

The file attachment content.

###### Implementation of

```ts
WhatsAppFileParams.file
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
WhatsAppFileParams.from
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "file";
```

Defined in: [messages/lib/classes/AbstractFileMessage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractFileMessage.ts#L11)

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
WhatsAppFileParams.to
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
WhatsAppFileParams.webhookUrl
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
WhatsAppFileParams.webhookVersion
```

###### Inherited from

[`AbstractFileMessage`](./Vonage-Messages.md)

***

### WhatsAppImage

Defined in: [messages/lib/classes/WhatsApp/WhatsAppImage.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppImage.ts#L9)

Represents an image message for WhatsApp.

#### Extends

- [`AbstractImageMessage`](./Vonage-Messages.md)

#### Implements

- [`WhatsAppImageParams`](./Vonage-Messages.md)

#### Constructors

##### new WhatsAppImage()

```ts
new WhatsAppImage(params): WhatsAppImage
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppImage.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppImage.ts#L37)

Sends an image message to a WhatsApp user.

###### Parameters

###### params

[`WhatsAppImageParams`](./Vonage-Messages.md)

The parameters for creating a WhatsApp image message.

###### Returns

[`WhatsAppImage`](./Vonage-Messages.md)

###### Example

```ts
import { WhatsAppImage } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppImage({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 image: {
   url: 'https://example.com/image.jpg',
   caption: 'This is an image message',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractImageMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "whatsapp";
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppImage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppImage.ts#L13)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
WhatsAppImageParams.clientRef
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### context?

```ts
optional context: WhatsAppContext;
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppImage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppImage.ts#L15)

An optional context used for quoting/replying to a specific meesage in a
conversation. When used, the WhatsApp UI will display the new message
along with a contextual bubble that displays the quoted/replied to
message's content

###### Implementation of

```ts
WhatsAppImageParams.context
```

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
WhatsAppImageParams.from
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### image

```ts
image: MessageImageType;
```

Defined in: [messages/lib/classes/AbstractImageMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractImageMessage.ts#L13)

The image attachment content.

###### Implementation of

```ts
WhatsAppImageParams.image
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "image";
```

Defined in: [messages/lib/classes/AbstractImageMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractImageMessage.ts#L12)

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
WhatsAppImageParams.to
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
WhatsAppImageParams.webhookUrl
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
WhatsAppImageParams.webhookVersion
```

###### Inherited from

[`AbstractImageMessage`](./Vonage-Messages.md)

***

### WhatsAppReaction

Defined in: [messages/lib/classes/WhatsApp/WhatsAppReaction.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppReaction.ts#L13)

Represents a reaction message for WhatsApp.

#### Extends

- [`AbstractMessage`](./Vonage-Messages.md)

#### Implements

- [`WhatsAppReactionParams`](./Vonage-Messages.md)

#### Constructors

##### new WhatsAppReaction()

```ts
new WhatsAppReaction(params): WhatsAppReaction
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppReaction.ts:62](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppReaction.ts#L62)

Sends a reaction message to a WhatsApp user.

###### Parameters

###### params

[`WhatsAppReactionParams`](./Vonage-Messages.md)

The parameters for creating a WhatsApp reaction message.

###### Returns

[`WhatsAppReaction`](./Vonage-Messages.md)

###### Examples

Send a reaction
```ts
import { WhatsAppReaction } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppReaction({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 reaction: {
   action: 'react',
   emoji: '😍',
 }
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

Remove reaction
```ts
import { WhatsAppReaction } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppReaction({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 reaction: {
   action: 'unreact',
 }
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "whatsapp";
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppReaction.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppReaction.ts#L17)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
WhatsAppReactionParams.clientRef
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### context?

```ts
optional context: WhatsAppContext;
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppReaction.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppReaction.ts#L21)

An optional context used for quoting/replying to a specific meesage in a
conversation. When used, the WhatsApp UI will display the new message
along with a contextual bubble that displays the quoted/replied to
message's content

###### Implementation of

```ts
WhatsAppReactionParams.context
```

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
WhatsAppReactionParams.from
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "reaction";
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppReaction.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppReaction.ts#L18)

##### reaction

```ts
reaction: WhatsAppReactionType;
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppReaction.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppReaction.ts#L19)

###### Implementation of

```ts
WhatsAppReactionParams.reaction
```

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
WhatsAppReactionParams.to
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
WhatsAppReactionParams.webhookUrl
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
WhatsAppReactionParams.webhookVersion
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

***

### WhatsAppSticker

Defined in: [messages/lib/classes/WhatsApp/WhatsAppSticker.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppSticker.ts#L14)

Represents a sticker message for WhatsApp.

#### Extends

- [`AbstractMessage`](./Vonage-Messages.md)

#### Implements

- [`WhatsAppStickerParams`](./Vonage-Messages.md)

#### Constructors

##### new WhatsAppSticker()

```ts
new WhatsAppSticker(params): WhatsAppSticker
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppSticker.ts:62](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppSticker.ts#L62)

Send a sticker message to a WhatsApp user.

###### Parameters

###### params

[`WhatsAppStickerParams`](./Vonage-Messages.md)

The parameters for creating a WhatsApp sticker message.

###### Returns

[`WhatsAppSticker`](./Vonage-Messages.md)

###### Examples

Send a sticker message with a sticker ID:
```ts
import { WhatsAppSticker } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppSticker({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 sticker: {
   id: '0-0',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

Send a sticker message with a sticker URL:
```ts
import { WhatsAppSticker } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppSticker({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 sticker: {
   url: 'https://example.com/sticker.png',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "whatsapp";
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppSticker.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppSticker.ts#L18)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
WhatsAppStickerParams.clientRef
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### context?

```ts
optional context: WhatsAppContext;
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppSticker.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppSticker.ts#L22)

An optional context used for quoting/replying to a specific meesage in a
conversation. When used, the WhatsApp UI will display the new message
along with a contextual bubble that displays the quoted/replied to
message's content

###### Implementation of

```ts
WhatsAppStickerParams.context
```

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
WhatsAppStickerParams.from
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "sticker";
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppSticker.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppSticker.ts#L19)

##### sticker

```ts
sticker: 
  | WhatsAppStickerIdType
  | WhatsAppStickerUrlType;
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppSticker.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppSticker.ts#L20)

The sticker to be sent, which can be either a sticker ID or a sticker URL.

###### Implementation of

```ts
WhatsAppStickerParams.sticker
```

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
WhatsAppStickerParams.to
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
WhatsAppStickerParams.webhookUrl
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
WhatsAppStickerParams.webhookVersion
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

***

### WhatsAppTemplate

Defined in: [messages/lib/classes/WhatsApp/WhatsAppTemplate.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppTemplate.ts#L14)

Represents a template message for WhatsApp.

#### Extends

- [`AbstractMessage`](./Vonage-Messages.md)

#### Implements

- [`WhatsAppTemplateParams`](./Vonage-Messages.md)

#### Constructors

##### new WhatsAppTemplate()

```ts
new WhatsAppTemplate(params): WhatsAppTemplate
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppTemplate.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppTemplate.ts#L54)

Send a template message to a WhatsApp user.

###### Parameters

###### params

[`WhatsAppTemplateParams`](./Vonage-Messages.md)

The parameters for creating a WhatsApp template message.

###### Returns

[`WhatsAppTemplate`](./Vonage-Messages.md)

###### Example

```ts
import { WhatsAppTemplate, WhatsAppLanguageCode } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppTemplate({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 whatsapp: {
   policy: 'deterministic',
   locale: WhatsAppLanguageCode.EN,
 },
 template: {
   name: 'your-template-name',
   parameters: [
     'foo',
     'bar',
   ],
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "whatsapp";
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppTemplate.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppTemplate.ts#L18)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
WhatsAppTemplateParams.clientRef
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### context?

```ts
optional context: WhatsAppContext;
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppTemplate.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppTemplate.ts#L23)

An optional context used for quoting/replying to a specific meesage in a
conversation. When used, the WhatsApp UI will display the new message
along with a contextual bubble that displays the quoted/replied to
message's content

###### Implementation of

```ts
WhatsAppTemplateParams.context
```

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
WhatsAppTemplateParams.from
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "template";
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppTemplate.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppTemplate.ts#L19)

##### template

```ts
template: WhatsAppTemplateType;
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppTemplate.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppTemplate.ts#L21)

The WhatsApp template to be sent.

###### Implementation of

```ts
WhatsAppTemplateParams.template
```

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
WhatsAppTemplateParams.to
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
WhatsAppTemplateParams.webhookUrl
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
WhatsAppTemplateParams.webhookVersion
```

###### Inherited from

[`AbstractMessage`](./Vonage-Messages.md)

##### whatsapp

```ts
whatsapp: WhatsAppPolicyType;
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppTemplate.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppTemplate.ts#L20)

WhatsApp policy type for the template message.

###### Implementation of

```ts
WhatsAppTemplateParams.whatsapp
```

***

### WhatsAppText

Defined in: [messages/lib/classes/WhatsApp/WhatsAppText.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppText.ts#L9)

Represents a text message for WhatsApp.

#### Extends

- [`AbstractTextMessage`](./Vonage-Messages.md)

#### Implements

- [`WhatsAppTextParams`](./Vonage-Messages.md)

#### Constructors

##### new WhatsAppText()

```ts
new WhatsAppText(params): WhatsAppText
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppText.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppText.ts#L34)

Send a WhatsApp text message.

###### Parameters

###### params

[`WhatsAppTextParams`](./Vonage-Messages.md)

The parameters for creating a WhatsApp text message.

###### Returns

[`WhatsAppText`](./Vonage-Messages.md)

###### Example

```ts
import { WhatsAppText } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppText({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 text: 'Hello world',
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractTextMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "whatsapp";
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppText.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppText.ts#L13)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
WhatsAppTextParams.clientRef
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### context?

```ts
optional context: WhatsAppContext;
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppText.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppText.ts#L15)

An optional context used for quoting/replying to a specific meesage in a
conversation. When used, the WhatsApp UI will display the new message
along with a contextual bubble that displays the quoted/replied to
message's content

###### Implementation of

```ts
WhatsAppTextParams.context
```

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
WhatsAppTextParams.from
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "text";
```

Defined in: [messages/lib/classes/AbstractTextMessage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractTextMessage.ts#L14)

The type of message, which is 'text' for text messages.

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### text

```ts
text: string;
```

Defined in: [messages/lib/classes/AbstractTextMessage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractTextMessage.ts#L19)

The text content of the message.

###### Implementation of

```ts
WhatsAppTextParams.text
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
WhatsAppTextParams.to
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
WhatsAppTextParams.webhookUrl
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
WhatsAppTextParams.webhookVersion
```

###### Inherited from

[`AbstractTextMessage`](./Vonage-Messages.md)

***

### WhatsAppVideo

Defined in: [messages/lib/classes/WhatsApp/WhatsAppVideo.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppVideo.ts#L9)

Represents a video message for WhatsApp.

#### Extends

- [`AbstractVideoMessage`](./Vonage-Messages.md)

#### Implements

- [`WhatsAppVideoParams`](./Vonage-Messages.md)

#### Constructors

##### new WhatsAppVideo()

```ts
new WhatsAppVideo(params): WhatsAppVideo
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppVideo.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppVideo.ts#L38)

Sends a video message to a WhatsApp user.

###### Parameters

###### params

[`WhatsAppVideoParams`](./Vonage-Messages.md)

The parameters for creating a WhatsApp video message.

###### Returns

[`WhatsAppVideo`](./Vonage-Messages.md)

###### Example

```ts
import { WhatsAppVideo } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppVideo({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 video: {
   url: 'https://example.com/video.mp4',
   caption: 'This is a video message',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

###### Overrides

[`AbstractVideoMessage`](./Vonage-Messages.md)

#### Properties

##### channel

```ts
channel: "whatsapp";
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppVideo.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppVideo.ts#L13)

##### clientRef?

```ts
optional clientRef: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L20)

An optional client reference for the message.

###### Implementation of

```ts
WhatsAppVideoParams.clientRef
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### context?

```ts
optional context: WhatsAppContext;
```

Defined in: [messages/lib/classes/WhatsApp/WhatsAppVideo.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/WhatsApp/WhatsAppVideo.ts#L15)

An optional context used for quoting/replying to a specific meesage in a
conversation. When used, the WhatsApp UI will display the new message
along with a contextual bubble that displays the quoted/replied to
message's content

###### Implementation of

```ts
WhatsAppVideoParams.context
```

##### from

```ts
from: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L15)

The sender of the message.

###### Implementation of

```ts
WhatsAppVideoParams.from
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### messageType

```ts
messageType: "video";
```

Defined in: [messages/lib/classes/AbstractVideoMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVideoMessage.ts#L15)

The type of message, which is 'video' for video messages.

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### to

```ts
to: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L10)

The recipient of the message.

###### Implementation of

```ts
WhatsAppVideoParams.to
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### video

```ts
video: MessageVideoType;
```

Defined in: [messages/lib/classes/AbstractVideoMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractVideoMessage.ts#L20)

The video content of the message.

###### Implementation of

```ts
WhatsAppVideoParams.video
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Defined in: [messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L27)

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

```ts
WhatsAppVideoParams.webhookUrl
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Defined in: [messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/classes/AbstractMessage.ts#L36)

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

```ts
WhatsAppVideoParams.webhookVersion
```

###### Inherited from

[`AbstractVideoMessage`](./Vonage-Messages.md)

***

### AnyChannel

```ts
type AnyChannel = 
  | AnyMessengerChannel
  | AnyMMSChannel
  | AnyViberChannel
  | AnyWhatsAppChannel
  | SMSChannel
  | AnyRCSChannel;
```

Defined in: [messages/lib/types/Channels/index.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/index.ts#L19)

Represents a union type that can be any of the specific channel message
parameters or configurations, including Messenger, MMS, Viber, WhatsApp, or SMS.

***

### AnyMessengerChannel

```ts
type AnyMessengerChannel = object & AnyMessengerParams;
```

Defined in: [messages/lib/types/Channels/Messenger/index.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Messenger/index.ts#L38)

Represents a union type that includes the 'channel' property set to 'messenger'
along with any of the Messenger-specific message parameters or MessengerType.

#### Type declaration

##### channel

```ts
channel: MESSENGER;
```

The channel through which the message will be sent, which is 'messenger' for Messenger.

***

### AnyMMSChannel

```ts
type AnyMMSChannel = object & AnyMMSParams;
```

Defined in: [messages/lib/types/Channels/MMS/index.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/MMS/index.ts#L30)

Represents a union type that includes the 'channel' property set to 'mms'
along with any of the MMS-specific message parameters.

#### Type declaration

##### channel

```ts
channel: MMS;
```

The channel through which the message will be sent, which is 'mms' for MMS.

***

### AnyRCSChannel

```ts
type AnyRCSChannel = 
  | RCSCustomParams
  | RCSFileParams
  | RCSImageParams
  | RCSTextParams
  | RCSVideoParams;
```

Defined in: [messages/lib/types/Channels/RCS/index.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/RCS/index.ts#L13)

***

### AnyViberChannel

```ts
type AnyViberChannel = object & AnyViberParams;
```

Defined in: [messages/lib/types/Channels/Viber/index.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Viber/index.ts#L39)

Represents a union type that includes the 'channel' property set to 'viber'
along with any of the Viber-specific message parameters or configurations.

#### Type declaration

##### channel

```ts
channel: VIBER;
```

The channel through which the message will be sent, which is 'viber' for Viber.

***

### AnyWhatsAppChannel

```ts
type AnyWhatsAppChannel = object & AnyWhatsAppParams;
```

Defined in: [messages/lib/types/Channels/WhatsApp/index.ts:56](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/index.ts#L56)

Represents a union type that includes the 'channel' property set to
'whatsapp_service' along with any of the WhatsApp-specific message parameters or
configurations.

#### Type declaration

##### channel

```ts
channel: WHATSAPP;
```

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

***

### MessageAudioType

```ts
type MessageAudioType = object;
```

Defined in: [messages/lib/types/MessageAudioType.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/MessageAudioType.ts#L4)

Represents an audio message type.

#### Type declaration

##### url

```ts
url: string;
```

The URL of the audio attachment.

***

### MessageFileType

```ts
type MessageFileType = object;
```

Defined in: [messages/lib/types/MessageFileType.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/MessageFileType.ts#L4)

Represents a file message type.

#### Type declaration

##### url

```ts
url: string;
```

The URL of the file attachment.

***

### MessageImageType

```ts
type MessageImageType = object;
```

Defined in: [messages/lib/types/MessageImageType.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/MessageImageType.ts#L4)

Represents an image message type.

#### Type declaration

##### url

```ts
url: string;
```

The URL of the image attachment.

***

### MessageParams

```ts
type MessageParams = object;
```

Defined in: [messages/lib/types/MessageParams.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/MessageParams.ts#L4)

Represents the parameters for a message.

#### Type declaration

##### clientRef?

```ts
optional clientRef: string;
```

Client reference of up to 100 characters.
The reference will be present in every message status.

##### from

```ts
from: string;
```

The ID of the message sender.

##### to

```ts
to: string;
```

The ID of the message recipient.

##### webhookUrl?

```ts
optional webhookUrl: string;
```

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

##### webhookVersion?

```ts
optional webhookVersion: "v0.1" | "v1";
```

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

***

### MessageParamsAudio

```ts
type MessageParamsAudio = object & MessageParams;
```

Defined in: [messages/lib/types/MessageParamsAudio.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/MessageParamsAudio.ts#L7)

Represents the parameters for a message with audio.

#### Type declaration

##### audio

```ts
audio: MessageAudioType;
```

The audio message content.

***

### MessageParamsFile

```ts
type MessageParamsFile = object & MessageParams;
```

Defined in: [messages/lib/types/MessageParamsFile.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/MessageParamsFile.ts#L7)

Represents the parameters for a message with a file attachment.

#### Type declaration

##### file

```ts
file: MessageFileType;
```

The file attachment content.

***

### MessageParamsImage

```ts
type MessageParamsImage = object & MessageParams;
```

Defined in: [messages/lib/types/MessageParamsImage.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/MessageParamsImage.ts#L7)

Represents the parameters for a message with an image attachment.

#### Type declaration

##### image

```ts
image: MessageImageType;
```

The image attachment content.

##### ttl?

```ts
optional ttl: number;
```

The amount of time in seconds the message will live for

***

### MessageParamsText

```ts
type MessageParamsText = object & MessageParams;
```

Defined in: [messages/lib/types/MessageParamsText.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/MessageParamsText.ts#L6)

Represents the parameters for a text message.

#### Type declaration

##### text

```ts
text: string;
```

The text content of the message.

***

### MessageParamsVcard

```ts
type MessageParamsVcard = MessageVcardParams & MessageParams;
```

Defined in: [messages/lib/types/MessageParamsVcard.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/MessageParamsVcard.ts#L7)

Represents the parameters for a message containing a vCard.

***

### MessageParamsVideo

```ts
type MessageParamsVideo = object & MessageParams;
```

Defined in: [messages/lib/types/MessageParamsVideo.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/MessageParamsVideo.ts#L7)

Represents the parameters for a message containing a video.

#### Type declaration

##### video

```ts
video: MessageVideoType;
```

The video information to be included in the message.

***

### MessageSuccess

```ts
type MessageSuccess = object;
```

Defined in: [messages/lib/types/MessageSuccess.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/MessageSuccess.ts#L1)

#### Type declaration

##### messageUUID

```ts
messageUUID: string;
```

***

### MessageSuccessResponse

```ts
type MessageSuccessResponse = object;
```

Defined in: [messages/lib/types/Responses/MessageSuccessResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Responses/MessageSuccessResponse.ts#L12)

Represents a successful response received when sending a message.

This type includes a `message_uuid` field, which is a unique identifier for the sent message.

#### Type declaration

##### message\_uuid

```ts
message_uuid: string;
```

A unique identifier for the sent message.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

***

### MessageVcardParams

```ts
type MessageVcardParams = object;
```

Defined in: [messages/lib/types/MessageVcardType.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/MessageVcardType.ts#L16)

Represents a vCard message type.

#### Type declaration

##### vcard

```ts
vcard: MessageVcardType;
```

***

### MessageVcardType

```ts
type MessageVcardType = object;
```

Defined in: [messages/lib/types/MessageVcardType.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/MessageVcardType.ts#L1)

#### Type declaration

##### caption?

```ts
optional caption: string;
```

Additional text to accompany the vCard.

##### url

```ts
url: string;
```

The URL of the vCard attachment.

***

### MessageVideoType

```ts
type MessageVideoType = object;
```

Defined in: [messages/lib/types/MessageVideoType.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/MessageVideoType.ts#L4)

Represents a video message type.

#### Type declaration

##### url

```ts
url: string;
```

The URL of the video attachment.

***

### RCSCustomParams

```ts
type RCSCustomParams = MessageParams & object;
```

Defined in: [messages/lib/types/Channels/RCS/RCSCustomParams.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/RCS/RCSCustomParams.ts#L7)

Represents the parameters for sending a custom message using RCS.

#### Type declaration

##### channel?

```ts
optional channel: RCS;
```

The channel to send to. You must provide `rcs` in this field.

##### custom

```ts
custom: Record<string, unknown>;
```

A custom payload. The schema of a custom object can vary widely.

##### ttl?

```ts
optional ttl: number;
```

The duration in seconds the delivery of a message will be attempted. By
default Vonage attempts delivery for 72 hours, however the maximum
effective value depends on the operator and is typically 24 - 48 hours.
We recommend this value should be kept at its default or at least 30 minutes.

***

### RCSFileParams

```ts
type RCSFileParams = MessageParamsFile & object;
```

Defined in: [messages/lib/types/Channels/RCS/RCSFileParams.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/RCS/RCSFileParams.ts#L7)

Represents the parameters for sending a file message using RCS.

#### Type declaration

##### channel?

```ts
optional channel: RCS;
```

The channel to send to. You must provide `rcs` in this field.

##### ttl?

```ts
optional ttl: number;
```

The duration in seconds the delivery of a message will be attempted. By
default Vonage attempts delivery for 72 hours, however the maximum
effective value depends on the operator and is typically 24 - 48 hours.
We recommend this value should be kept at its default or at least 30 minutes.

***

### RCSImageParams

```ts
type RCSImageParams = MessageParamsImage & object;
```

Defined in: [messages/lib/types/Channels/RCS/RCSImageParams.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/RCS/RCSImageParams.ts#L7)

Represents the parameters for sending an image message using RCS.

#### Type declaration

##### channel?

```ts
optional channel: RCS;
```

The channel to send to. You must provide `rcs` in this field.

***

### RCSTextParams

```ts
type RCSTextParams = MessageParams & object;
```

Defined in: [messages/lib/types/Channels/RCS/RCSTextParams.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/RCS/RCSTextParams.ts#L7)

Represents the parameters for sending a text message using RCS.

#### Type declaration

##### channel?

```ts
optional channel: RCS;
```

The channel to send to. You must provide `rcs` in this field.

##### text

```ts
text: string;
```

The text of the message to send. Limited to 3072 characters, including unicode.

##### ttl?

```ts
optional ttl: number;
```

The duration in seconds the delivery of a message will be attempted. By
default Vonage attempts delivery for 72 hours, however the maximum
effective value depends on the operator and is typically 24 - 48 hours.
We recommend this value should be kept at its default or at least 30 minutes.

***

### RCSVideoParams

```ts
type RCSVideoParams = MessageParams & object;
```

Defined in: [messages/lib/types/Channels/RCS/RCSVideoParams.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/RCS/RCSVideoParams.ts#L8)

Represents the parameters for sending a video message using RCS.

#### Type declaration

##### channel?

```ts
optional channel: RCS;
```

The channel to send to. You must provide `rcs` in this field.

##### ttl?

```ts
optional ttl: number;
```

The duration in seconds the delivery of a message will be attempted. By
default Vonage attempts delivery for 72 hours, however the maximum
effective value depends on the operator and is typically 24 - 48 hours.
We recommend this value should be kept at its default or at least 30 minutes.

##### video

```ts
video: MessageVideoType;
```

***

### SendMessageParams

```ts
type SendMessageParams = 
  | AnyMessengerParams
  | AnyViberParams
  | AnyWhatsAppParams
  | AnyMMSParams
  | SMSParams;
```

Defined in: [messages/lib/types/SendMessageParams.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/SendMessageParams.ts#L15)

Represents parameters for sending various types of messages.
This union type can be used to send messages across different platforms like
Messenger, MMS, SMS, Viber, WhatsApp, etc.
Use the corresponding Type for the specific message type you want to send.

***

### SMSChannel

```ts
type SMSChannel = object & SMSParams;
```

Defined in: [messages/lib/types/Channels/SMSParams.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/SMSParams.ts#L53)

Represents an SMS channel message, combining the channel type with SMS-specific parameters.

This type includes the `channel` field specifying the SMS channel and combines
it with the SMS message parameters defined in `SMSParams`.

#### Type declaration

##### channel

```ts
channel: SMS;
```

##### sms?

```ts
optional sms: SMSExtraParams;
```

##### ttl?

```ts
optional ttl: number;
```

The duration in seconds the delivery of an SMS will be attempted. By
default Vonage attempts delivery for 72 hours, however the maximum
effective value depends on the operator and is typically 24 - 48 hours.
We recommend this value should be kept at its default or at least 30 minutes.

***

### SMSExtraParams

```ts
type SMSExtraParams = object;
```

Defined in: [messages/lib/types/Channels/SMSParams.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/SMSParams.ts#L18)

#### Type declaration

##### contentId?

```ts
optional contentId: string;
```

A string parameter that satisfies regulatory requirements when sending
an SMS to specific countries.

##### encodingType?

```ts
optional encodingType: "unicode" | "text" | "auto";
```

The encoding type to use for the message. If set to either text or
unicode the specified type will be used. If set to auto (the default),
the Messages API will automatically set the type based on the content
of text; i.e. if unicode characters are detected in text, then the
message will be encoded as unicode, and otherwise as text.

###### Link

https://api.support.vonage.com/hc/en-us/sections/200622473-Country-Specific-Features-and-Restrictions

##### entityId?

```ts
optional entityId: string;
```

A string parameter that satisfies regulatory requirements when sending
an SMS to specific countries.

###### Link

https://api.support.vonage.com/hc/en-us/sections/200622473-Country-Specific-Features-and-Restrictions

***

### UpdateMessageRequest

```ts
type UpdateMessageRequest = object;
```

Defined in: [messages/lib/types/Requests/UpdateMessageRequest.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/UpdateMessageRequest.ts#L6)

The request object for the Messages.update method.

#### Type declaration

##### status

```ts
status: UpdateMessageStatus | string;
```

The status to set for the message.

This value depends on the type of message that was sent. The SDK has no way
to know which value will be correct for the message. Confirm with the API
specification or the API documentation which value is correct for the
message [https://developer.vonage.com/en/api/messages#UpdateMessage](https://developer.vonage.com/en/api/messages#UpdateMessage).

***

### WhatsAppContext

```ts
type WhatsAppContext = object;
```

Defined in: [messages/lib/types/Channels/WhatsApp/WhatsAppParams.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/WhatsAppParams.ts#L3)

#### Type declaration

##### messageUUID

```ts
messageUUID: string;
```

The UUID of the message being replied to/quoted.

***

### WhatsAppCustomType

```ts
type WhatsAppCustomType = object;
```

Defined in: [messages/lib/types/Channels/WhatsApp/WhatsAppCustomType.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/WhatsAppCustomType.ts#L6)

Represents a custom WhatsApp message type with arbitrary properties.

#### Index Signature

```ts
[key: string]: unknown
```

***

### WhatsAppFileParams

```ts
type WhatsAppFileParams = object & WhatsAppParams;
```

Defined in: [messages/lib/types/Channels/WhatsApp/WhatsAppFileParams.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/WhatsAppFileParams.ts#L9)

Represents a WhatsApp file message type.

#### Type declaration

##### file

```ts
file: object & MessageFileType;
```

The file attachment content.

###### Type declaration

###### caption?

```ts
optional caption: string;
```

An optional caption to accompany the file.

###### name?

```ts
optional name: string;
```

Optional parameter that specifies the name of the file being sent. If not
included, the value for caption will be used as the file name. If neither
name or caption are included, the file name will be parsed from the url.

***

### WhatsAppParams

```ts
type WhatsAppParams = object & MessageParams;
```

Defined in: [messages/lib/types/Channels/WhatsApp/WhatsAppParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/WhatsAppParams.ts#L10)

#### Type declaration

##### context?

```ts
optional context: WhatsAppContext;
```

An optional context used for quoting/replying to a specific meesage in a
conversation. When used, the WhatsApp UI will display the new message
along with a contextual bubble that displays the quoted/replied to
message's content

***

### WhatsAppPolicyType

```ts
type WhatsAppPolicyType = object;
```

Defined in: [messages/lib/types/Channels/WhatsApp/WhatsAppPolicyType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/WhatsAppPolicyType.ts#L8)

Represents a WhatsApp policy type for deterministic messaging.

#### Type declaration

##### locale

```ts
locale: WhatsAppLanguageCode;
```

The locale for the WhatsApp message, following the WhatsApp language code.

##### policy

```ts
policy: "deterministic";
```

The policy type, which is set to 'deterministic'.

***

### WhatsAppReactionRequest

```ts
type WhatsAppReactionRequest = object;
```

Defined in: [messages/lib/types/Requests/WhatsAppReactionRequest.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/WhatsAppReactionRequest.ts#L1)

#### Type declaration

##### channel

```ts
channel: "whatsapp";
```

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### context

```ts
context: object;
```

A context used for quoting/replying/reacting to a specific message in a
conversation. When used for quoting or replying, the WhatsApp UI will
display the new message along with a contextual bubble that displays the
quoted/replied to message's content. When used for reacting the WhatsApp
UI will display the reaction emoji below the reacted to message.

###### context.message\_uuid

```ts
context.message_uuid: string;
```

The UUID of the message being quoted/replied/reacted to.

##### from

```ts
from: string;
```

The sender's identifier.

##### message\_type

```ts
message_type: "reaction";
```

The type of the message, which is 'reaction' for a text message.

##### reaction

```ts
reaction: object;
```

###### reaction.action

```ts
reaction.action: "react" | "unreact";
```

The action taken.

###### reaction.emoji?

```ts
optional reaction.emoji: string;
```

The emoji used as a reaction.

##### to

```ts
to: string;
```

The recipient's identifier.

##### webhook\_url

```ts
webhook_url: string;
```

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

##### webhook\_version

```ts
webhook_version: "v0.1" | "v1";
```

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

***

### WhatsAppReactionType

```ts
type WhatsAppReactionType = object;
```

Defined in: [messages/lib/types/Channels/WhatsApp/WhatAppReactionType.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/WhatAppReactionType.ts#L1)

#### Type declaration

##### action

```ts
action: "react" | "unreact";
```

The action taken.

##### emoji?

```ts
optional emoji: string;
```

The emoji used as a reaction.

***

### WhatsAppStickerIdType

```ts
type WhatsAppStickerIdType = object;
```

Defined in: [messages/lib/types/Channels/WhatsApp/WhatsAppStickerIdType.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/WhatsAppStickerIdType.ts#L6)

Represents a WhatsApp sticker ID type.

#### Type declaration

##### id

```ts
id: string;
```

The ID of the WhatsApp sticker.

***

### WhatsAppStickerUrlType

```ts
type WhatsAppStickerUrlType = object;
```

Defined in: [messages/lib/types/Channels/WhatsApp/WhatsAppStickerUrlType.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/WhatsAppStickerUrlType.ts#L6)

Represents a WhatsApp sticker by URL.

#### Type declaration

##### url

```ts
url: string;
```

The URL of the WhatsApp sticker.

***

### WhatsAppTemplateType

```ts
type WhatsAppTemplateType = object;
```

Defined in: [messages/lib/types/Channels/WhatsApp/WhatsAppTemplateType.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/WhatsAppTemplateType.ts#L6)

Represents a WhatsApp template for sending structured template messages.

#### Type declaration

##### name

```ts
name: string;
```

The name of the WhatsApp template.

##### parameters

```ts
parameters: string[];
```

An array of parameters for the WhatsApp template.

## Parameters

### AnyMessengerParams

```ts
type AnyMessengerParams = 
  | MessengerAudioParams
  | MessengerFileParams
  | MessengerImageParams
  | MessengerParams
  | MessengerTextParams
  | MessengerType
  | MessengerVideoParams;
```

Defined in: [messages/lib/types/Channels/Messenger/index.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Messenger/index.ts#L25)

Represents a union type that can be any of the Messenger-specific message
parameters or MessengerType.

***

### AnyMMSParams

```ts
type AnyMMSParams = 
  | MMSAudioParams
  | MMSImageParams
  | MMSVcardParams
  | MMSVideoParams;
```

Defined in: [messages/lib/types/Channels/MMS/index.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/MMS/index.ts#L18)

Represents a union type that can be any of the MMS-specific message parameters.

***

### AnyViberParams

```ts
type AnyViberParams = 
  | ViberAction
  | ViberActionParams
  | ViberFileParams
  | ViberImageParams
  | ViberService
  | ViberTextParams
  | ViberVideoParams;
```

Defined in: [messages/lib/types/Channels/Viber/index.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Viber/index.ts#L24)

Represents a union type that can be any of the Viber-specific message
parameters or configurations.

***

### AnyWhatsAppParams

```ts
type AnyWhatsAppParams = 
  | WhatsAppAudioParams
  | WhatsAppCustomParams
  | WhatsAppFileParams
  | WhatsAppImageParams
  | WhatsAppStickerIdType
  | WhatsAppStickerParams
  | WhatsAppTemplateParams
  | WhatsAppTextParams
  | WhatsAppReactionParams
  | WhatsAppVideoParams;
```

Defined in: [messages/lib/types/Channels/WhatsApp/index.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/index.ts#L37)

Represents a union type that can be any of the WhatsApp-specific message
parameters or configurations.

***

### MessengerAudioParams

```ts
type MessengerAudioParams = MessengerParams & MessageParamsAudio;
```

Defined in: [messages/lib/types/Channels/Messenger/MessengerAudioParams.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Messenger/MessengerAudioParams.ts#L11)

Represents parameters for sending an audio message via the Messenger platform.
Combines parameters from both MessengerParams and MessageParamsAudio.

***

### MessengerFileParams

```ts
type MessengerFileParams = object & MessengerParams;
```

Defined in: [messages/lib/types/Channels/Messenger/MessengerFileParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Messenger/MessengerFileParams.ts#L10)

Represents parameters for sending a file message via the Messenger platform.

#### Type declaration

##### file

```ts
file: MessageFileType;
```

***

### MessengerImageParams

```ts
type MessengerImageParams = MessengerParams & MessageParamsImage;
```

Defined in: [messages/lib/types/Channels/Messenger/MessengerImageParams.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Messenger/MessengerImageParams.ts#L11)

Represents parameters for sending an image message via the Messenger platform.
Combines parameters from both MessengerParams and MessageParamsImage.

***

### MessengerParams

```ts
type MessengerParams = object;
```

Defined in: [messages/lib/types/Channels/Messenger/MessengerParams.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Messenger/MessengerParams.ts#L9)

Represents parameters specific to the Messenger platform.

#### Type declaration

##### messenger

```ts
messenger: MessengerType;
```

***

### MessengerTextParams

```ts
type MessengerTextParams = MessengerParams & MessageParamsText;
```

Defined in: [messages/lib/types/Channels/Messenger/MessengerTextParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Messenger/MessengerTextParams.ts#L10)

Represents parameters for sending a text message via the Messenger platform.

***

### MessengerType

```ts
type MessengerType = object;
```

Defined in: [messages/lib/types/Channels/Messenger/MessengerType.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Messenger/MessengerType.ts#L9)

Represents the type of message to be sent via the Messenger platform.

#### Type declaration

##### category

```ts
category: MessengerCategory;
```

The category of the Messenger message.

##### tag?

```ts
optional tag: string;
```

An optional tag describing the type and relevance of the 1:1 communication between your app and the end user.

***

### MessengerVideoParams

```ts
type MessengerVideoParams = MessengerParams & MessageParamsVideo;
```

Defined in: [messages/lib/types/Channels/Messenger/MessengerVideoParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Messenger/MessengerVideoParams.ts#L10)

Represents parameters for sending a video message via the Messenger platform.

***

### MMSAudioParams

```ts
type MMSAudioParams = MessageParams & MessageAudioType;
```

Defined in: [messages/lib/types/Channels/MMS/MMSAudioParams.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/MMS/MMSAudioParams.ts#L13)

Represents the parameters for sending an audio message on the MMS channel.

This type combines the common message parameters from `MessageParams` with audio-specific parameters
defined in `MessageAudioType`. It is used when creating an audio message for the MMS channel.

***

### MMSImageParams

```ts
type MMSImageParams = MessageParams & MessageImageType;
```

Defined in: [messages/lib/types/Channels/MMS/MMSImageParams.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/MMS/MMSImageParams.ts#L13)

Represents the parameters for sending an image message on the MMS channel.

This type combines the common message parameters from `MessageParams` with image-specific parameters
defined in `MessageImageType`. It is used when creating an image message for the MMS channel.

***

### MMSVcardParams

```ts
type MMSVcardParams = object & MessageParams & MessageVcardType;
```

Defined in: [messages/lib/types/Channels/MMS/MMSVcardParams.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/MMS/MMSVcardParams.ts#L13)

Represents the parameters for sending a vCard message on the MMS channel.

This type combines the common message parameters from `MessageParams` with vCard-specific parameters
defined in `MessageVcardType`. It is used when creating a vCard message for the MMS channel.

#### Type declaration

##### ttl?

```ts
optional ttl: number;
```

The amount of time in seconds the message will live for

***

### MMSVideoParams

```ts
type MMSVideoParams = MessageParams & MessageVideoType;
```

Defined in: [messages/lib/types/Channels/MMS/MMSVideoParams.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/MMS/MMSVideoParams.ts#L13)

Represents the parameters for sending a video message on the MMS channel.

This type combines the common message parameters from `MessageParams` with video-specific parameters
defined in `MessageVideoType`. It is used when creating a video message for the MMS channel.

***

### SMSParams

```ts
type SMSParams = object & MessageParamsText;
```

Defined in: [messages/lib/types/Channels/SMSParams.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/SMSParams.ts#L16)

Represents the parameters for sending an SMS message.

This type is an alias for `MessageParamsText` and is used when creating an SMS message.

#### Type declaration

##### sms?

```ts
optional sms: SMSExtraParams;
```

#### Remarks

The purpose of this type is to ensure a consistent interface for SMS
message parameters, making it easier to extend or modify the type in the
future without impacting existing code that uses it.
It is based on the `MessageParamsText` type.

***

### ViberAction

```ts
type ViberAction = object;
```

Defined in: [messages/lib/types/Channels/Viber/ViberAction.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Viber/ViberAction.ts#L7)

Represents an action associated with a Viber message.

#### Type declaration

##### text

```ts
text: string;
```

The text displayed for the action.

##### url

```ts
url: string;
```

The URL to be opened when the action is triggered.

***

### ViberActionParams

```ts
type ViberActionParams = object & ViberService;
```

Defined in: [messages/lib/types/Channels/Viber/ViberActionParams.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Viber/ViberActionParams.ts#L9)

Represents parameters for a Viber action message.

#### Type declaration

##### action

```ts
action: ViberAction;
```

The action associated with the Viber message.

***

### ViberFileParams

```ts
type ViberFileParams = object & MessageParams;
```

Defined in: [messages/lib/types/Channels/Viber/ViberFileParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Viber/ViberFileParams.ts#L10)

Represents parameters for sending a file via Viber.

#### Type declaration

##### file

```ts
file: object & MessageFileType;
```

###### Type declaration

###### name?

```ts
optional name: string;
```

The name and extension of the file.

***

### ViberImageParams

```ts
type ViberImageParams = object & MessageParamsImage;
```

Defined in: [messages/lib/types/Channels/Viber/ViberImageParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Viber/ViberImageParams.ts#L10)

Represents parameters for sending an image via Viber.

#### Type declaration

##### viberService

```ts
viberService: ViberActionParams;
```

The Viber action parameters for sending the image.

***

### ViberService

```ts
type ViberService = object;
```

Defined in: [messages/lib/types/Channels/Viber/ViberService.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Viber/ViberService.ts#L10)

Represents parameters for a Viber service message.

#### Type declaration

##### action?

```ts
optional action: ViberAction;
```

##### category

```ts
category: ViberCategory;
```

The category of the Viber service message.

##### ttl

```ts
ttl: number;
```

The time-to-live (TTL) of the message to be delivered in seconds.
If the message is not delivered within this time, it will be deleted.

##### type

```ts
type: string;
```

The Viber-specific type definition.
To use "template," please contact your Vonage Account Manager to set up templates.
To find out more, please visit the product page.

***

### ViberTextParams

```ts
type ViberTextParams = object & MessageParamsText;
```

Defined in: [messages/lib/types/Channels/Viber/ViberTextParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Viber/ViberTextParams.ts#L10)

Represents parameters for sending a text message via Viber with action buttons.

#### Type declaration

##### text

```ts
text: string;
```

The text content of the message.

##### viberService

```ts
viberService: ViberActionParams;
```

The Viber service and action parameters for the message.

***

### ViberVideoParams

```ts
type ViberVideoParams = object & MessageParamsVideo;
```

Defined in: [messages/lib/types/Channels/Viber/ViberVideoParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/Viber/ViberVideoParams.ts#L10)

Represents parameters for sending a video message via Viber with action buttons.

#### Type declaration

##### viberService

```ts
viberService: object & ViberActionParams;
```

The Viber service, action parameters, and video message details.

###### Type declaration

###### duration

```ts
duration: string;
```

The duration of the video in seconds.

###### fileSize

```ts
fileSize: string;
```

The file size of the video in MB.

##### video

```ts
video: object;
```

The details of the video message to be sent.

###### video.caption?

```ts
optional video.caption: string;
```

The caption to be displayed with the video.

###### video.thumbUrl?

```ts
optional video.thumbUrl: string;
```

The URL of the thumbnail image to be displayed with the video.

###### video.url

```ts
video.url: string;
```

The URL of the video attachment.

***

### WhatsAppAudioParams

```ts
type WhatsAppAudioParams = object & WhatsAppParams & MessageParamsAudio;
```

Defined in: [messages/lib/types/Channels/WhatsApp/WhatsAppAudioParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/WhatsAppAudioParams.ts#L10)

Represents parameters for sending an audio message via WhatsApp.

#### Type declaration

##### ttl?

```ts
optional ttl: number;
```

The amount of time in seconds the message will live for

***

### WhatsAppCustomParams

```ts
type WhatsAppCustomParams = object & WhatsAppParams;
```

Defined in: [messages/lib/types/Channels/WhatsApp/WhatsAppCustomParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/WhatsAppCustomParams.ts#L10)

Represents parameters for sending a custom WhatsApp message with a file attachment.

#### Type declaration

##### custom

```ts
custom: WhatsAppCustomType;
```

The custom WhatsApp message type.

***

### WhatsAppImageParams

```ts
type WhatsAppImageParams = WhatsAppParams & MessageParamsImage;
```

Defined in: [messages/lib/types/Channels/WhatsApp/WhatsAppImageParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/WhatsAppImageParams.ts#L10)

Represents a WhatsApp image message type.

***

### WhatsAppReactionParams

```ts
type WhatsAppReactionParams = object & WhatsAppParams;
```

Defined in: [messages/lib/types/Channels/WhatsApp/WhatsAppReactionParams.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/WhatsAppReactionParams.ts#L9)

Represents WhatsApp reaction message parameters.

#### Type declaration

##### reaction

```ts
reaction: WhatsAppReactionType;
```

***

### WhatsAppStickerParams

```ts
type WhatsAppStickerParams = object & WhatsAppParams;
```

Defined in: [messages/lib/types/Channels/WhatsApp/WhatsAppStickerParams.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/WhatsAppStickerParams.ts#L11)

Represents WhatsApp sticker parameters for sending stickers in a message.

#### Type declaration

##### sticker

```ts
sticker: 
  | WhatsAppStickerIdType
  | WhatsAppStickerUrlType;
```

The sticker to be sent, which can be either a sticker ID or a sticker URL.

***

### WhatsAppTemplateParams

```ts
type WhatsAppTemplateParams = object & WhatsAppParams;
```

Defined in: [messages/lib/types/Channels/WhatsApp/WhatsAppTemplateParams.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/WhatsAppTemplateParams.ts#L11)

Represents WhatsApp template message parameters.

#### Type declaration

##### template

```ts
template: WhatsAppTemplateType;
```

The WhatsApp template to be sent.

##### whatsapp

```ts
whatsapp: WhatsAppPolicyType;
```

WhatsApp policy type for the template message.

***

### WhatsAppTextParams

```ts
type WhatsAppTextParams = WhatsAppParams & MessageParamsText;
```

Defined in: [messages/lib/types/Channels/WhatsApp/WhatsAppTextParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/WhatsAppTextParams.ts#L10)

Represents a text message type for WhatsApp.

***

### WhatsAppVideoParams

```ts
type WhatsAppVideoParams = object & WhatsAppParams & MessageParamsVideo;
```

Defined in: [messages/lib/types/Channels/WhatsApp/WhatsAppVideoParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Channels/WhatsApp/WhatsAppVideoParams.ts#L10)

Represents a video message type for WhatsApp.

#### Type declaration

##### ttl?

```ts
optional ttl: number;
```

The amount of time in seconds the message will live for

## Requests

### MessengerAudioRequest

```ts
type MessengerAudioRequest = object;
```

Defined in: [messages/lib/types/Requests/MessengerAudioRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/MessengerAudioRequest.ts#L13)

Represents a request to send an audio message via the Messenger channel.

#### Type declaration

##### audio

```ts
audio: object;
```

The audio content of the message, including the URL of the audio file.

###### audio.url

```ts
audio.url: string;
```

The URL of the audio file.

##### channel

```ts
channel: "messenger";
```

The channel for sending the message, which is set to 'messenger'.

##### client\_ref

```ts
client_ref: string;
```

A client reference string for tracking the message.

##### from

```ts
from: string;
```

The sender of the message.

##### message\_type

```ts
message_type: "audio";
```

The message type, which is set to 'audio' for an audio message.

##### messenger

```ts
messenger: MessengerType;
```

Additional details about the Messenger message type.

##### to

```ts
to: string;
```

The recipient of the message.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure request structure before it's transformed into `snake_case` for the API call.

***

### MessengerFileRequest

```ts
type MessengerFileRequest = object;
```

Defined in: [messages/lib/types/Requests/MessengerFileRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/MessengerFileRequest.ts#L13)

Represents a request to send a file message via the Messenger channel.

#### Type declaration

##### channel

```ts
channel: "messenger";
```

The channel for sending the message, which is set to 'messenger'.

##### client\_ref

```ts
client_ref: string;
```

A client reference string for tracking the message.

##### file

```ts
file: object;
```

The file content of the message, including the URL of the file.

###### file.url

```ts
file.url: string;
```

The URL of the file.

##### from

```ts
from: string;
```

The sender of the message.

##### message\_type

```ts
message_type: "file";
```

The message type, which is set to 'file' for a file message.

##### messenger

```ts
messenger: MessengerType;
```

Additional details about the Messenger message type.

##### to

```ts
to: string;
```

The recipient of the message.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure request structure before it's transformed into `snake_case` for the API call.

***

### MessengerImageRequest

```ts
type MessengerImageRequest = object;
```

Defined in: [messages/lib/types/Requests/MessengerImageRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/MessengerImageRequest.ts#L13)

Represents a request to send an image message via the Messenger channel.

#### Type declaration

##### channel

```ts
channel: "messenger";
```

The channel for sending the message, which is set to 'messenger'.

##### client\_ref

```ts
client_ref: string;
```

A client reference string for tracking the message.

##### from

```ts
from: string;
```

The sender of the message.

##### image

```ts
image: object;
```

The image content of the message, including the URL of the image.

###### image.url

```ts
image.url: string;
```

The URL of the image.

##### message\_type

```ts
message_type: "image";
```

The message type, which is set to 'image' for an image message.

##### messenger

```ts
messenger: MessengerType;
```

Additional details about the Messenger message type.

##### to

```ts
to: string;
```

The recipient of the message.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure request structure before it's transformed into `snake_case` for the API call.

***

### MessengerTextRequest

```ts
type MessengerTextRequest = object;
```

Defined in: [messages/lib/types/Requests/MessengerTextRequest.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/MessengerTextRequest.ts#L12)

Represents a request for sending a text message via the Messenger channel.

#### Type declaration

##### channel

```ts
channel: "messenger";
```

The channel through which the message will be sent, which is 'messenger' for Messenger.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### from

```ts
from: string;
```

The sender's phone number or identifier.

##### message\_type

```ts
message_type: "text";
```

The type of the message, which is 'text' for a text message.

##### messenger

```ts
messenger: MessengerType;
```

Additional information specific to the Messenger channel.

##### text

```ts
text: string;
```

The text content of the message.

##### to

```ts
to: string;
```

The recipient's phone number or identifier.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### MessengerVideoRequest

```ts
type MessengerVideoRequest = object;
```

Defined in: [messages/lib/types/Requests/MessengerVideoRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/MessengerVideoRequest.ts#L13)

Represents a request for sending a video message via the Messenger channel.

#### Type declaration

##### channel

```ts
channel: "messenger";
```

The channel through which the message will be sent, which is 'messenger' for Messenger.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### from

```ts
from: string;
```

The sender's phone number or identifier.

##### message\_type

```ts
message_type: "video";
```

The type of the message, which is 'video' for a video message.

##### messenger

```ts
messenger: MessengerType;
```

Additional information specific to the Messenger channel.

##### to

```ts
to: string;
```

The recipient's phone number or identifier.

##### video

```ts
video: object;
```

The video content of the message.

###### video.url

```ts
video.url: string;
```

The URL of the video to be sent in the message.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### MMSAudioRequest

```ts
type MMSAudioRequest = object;
```

Defined in: [messages/lib/types/Requests/MMSAudioRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/MMSAudioRequest.ts#L11)

Represents a request for sending an audio message via the MMS (Multimedia Messaging Service) channel.

#### Type declaration

##### audio

```ts
audio: object;
```

The audio content of the message, including the URL of the audio and an optional caption.

###### audio.caption?

```ts
optional audio.caption: string;
```

An optional caption or description for the audio message.

###### audio.url

```ts
audio.url: string;
```

The URL of the audio file to be sent in the message.

##### channel

```ts
channel: "mms";
```

The channel through which the message will be sent, which is 'mms' for MMS.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### from

```ts
from: string;
```

The sender's phone number or identifier.

##### message\_type

```ts
message_type: "audio";
```

The type of the message, which is 'audio' for an audio message.

##### to

```ts
to: string;
```

The recipient's phone number or identifier.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### MMSImageRequest

```ts
type MMSImageRequest = object;
```

Defined in: [messages/lib/types/Requests/MMSImageRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/MMSImageRequest.ts#L11)

Represents a request for sending an image message via the MMS (Multimedia Messaging Service) channel.

#### Type declaration

##### channel

```ts
channel: "mms";
```

The channel through which the message will be sent, which is 'mms' for MMS.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### from

```ts
from: string;
```

The sender's phone number or identifier.

##### image

```ts
image: object;
```

The image content of the message, including the URL of the image and an optional caption.

###### image.caption?

```ts
optional image.caption: string;
```

An optional caption or description for the image message.

###### image.url

```ts
image.url: string;
```

The URL of the image file to be sent in the message.

##### message\_type

```ts
message_type: "image";
```

The type of the message, which is 'image' for an image message.

##### to

```ts
to: string;
```

The recipient's phone number or identifier.

##### ttl?

```ts
optional ttl: number;
```

The amount of time in seconds the message will live for

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### MMSVcardRequest

```ts
type MMSVcardRequest = object;
```

Defined in: [messages/lib/types/Requests/MMSVcardRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/MMSVcardRequest.ts#L11)

Represents a request for sending a vCard message via the MMS (Multimedia Messaging Service) channel.

#### Type declaration

##### channel

```ts
channel: "mms";
```

The channel through which the message will be sent, which is 'mms' for MMS.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### from

```ts
from: string;
```

The sender's phone number or identifier.

##### message\_type

```ts
message_type: "vcard";
```

The type of the message, which is 'vcard' for a vCard message.

##### to

```ts
to: string;
```

The recipient's phone number or identifier.

##### vcard

```ts
vcard: object;
```

The vCard content of the message, including the URL of the vCard file.

###### vcard.url

```ts
vcard.url: string;
```

The URL of the vCard file to be sent in the message.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### MMSVideoRequest

```ts
type MMSVideoRequest = object;
```

Defined in: [messages/lib/types/Requests/MMSVideoRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/MMSVideoRequest.ts#L11)

Represents a request for sending a video message via the MMS (Multimedia Messaging Service) channel.

#### Type declaration

##### channel

```ts
channel: "mms";
```

The channel through which the message will be sent, which is 'mms' for MMS.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### from

```ts
from: string;
```

The sender's phone number or identifier.

##### message\_type

```ts
message_type: "video";
```

The type of the message, which is 'video' for a video message.

##### to

```ts
to: string;
```

The recipient's phone number or identifier.

##### video

```ts
video: object;
```

The video content of the message, including the URL of the video file and an optional caption.

###### video.caption?

```ts
optional video.caption: string;
```

An optional caption for the video.

###### video.url

```ts
video.url: string;
```

The URL of the video file to be sent in the message.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### SMSMessageRequest

```ts
type SMSMessageRequest = object;
```

Defined in: [messages/lib/types/Requests/SMSMessageRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/SMSMessageRequest.ts#L11)

Represents a request for sending a text message via the SMS (Short Message Service) channel.

#### Type declaration

##### channel

```ts
channel: "sms";
```

The channel through which the message will be sent, which is 'sms' for SMS.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### from

```ts
from: string;
```

The sender's phone number or identifier.

##### message\_type

```ts
message_type: "text";
```

The type of the message, which is 'text' for a text message.

##### sms?

```ts
optional sms: object;
```

###### sms.content\_id?

```ts
optional sms.content_id: string;
```

A string parameter that satisfies regulatory requirements when sending
an SMS to specific countries.

###### sms.encoding\_type?

```ts
optional sms.encoding_type: "unicode" | "text" | "auto";
```

The encoding type to use for the message. If set to either text or
unicode the specified type will be used. If set to auto (the default),
the Messages API will automatically set the type based on the content
of text; i.e. if unicode characters are detected in text, then the
message will be encoded as unicode, and otherwise as text.

###### Link

https://api.support.vonage.com/hc/en-us/sections/200622473-Country-Specific-Features-and-Restrictions

###### sms.entity\_id?

```ts
optional sms.entity_id: string;
```

A string parameter that satisfies regulatory requirements when sending
an SMS to specific countries.

###### Link

https://api.support.vonage.com/hc/en-us/sections/200622473-Country-Specific-Features-and-Restrictions

##### text

```ts
text: string;
```

The text content of the message.

##### to

```ts
to: string;
```

The recipient's phone number.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### ViberFileRequest

```ts
type ViberFileRequest = object;
```

Defined in: [messages/lib/types/Requests/ViberFileRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/ViberFileRequest.ts#L13)

Represents a request for sending a file message via the Viber Service channel.

#### Type declaration

##### channel

```ts
channel: "viber_service";
```

The channel through which the message will be sent, which is 'viber_service' for Viber Service.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### file

```ts
file: object;
```

The file content to be sent, including the URL and name.

###### file.name

```ts
file.name: string;
```

The name of the file.

###### file.url

```ts
file.url: string;
```

The URL of the file to be sent.

##### from

```ts
from: string;
```

The sender's identifier.

##### message\_type

```ts
message_type: "file";
```

The type of the message, which is 'file' for a file message.

##### to

```ts
to: string;
```

The recipient's identifier.

##### viber\_service

```ts
viber_service: ViberService;
```

The Viber service configuration.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### ViberImageRequest

```ts
type ViberImageRequest = object;
```

Defined in: [messages/lib/types/Requests/ViberImageRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/ViberImageRequest.ts#L13)

Represents a request for sending an image message via the Viber Service channel.

#### Type declaration

##### channel

```ts
channel: "viber_service";
```

The channel through which the message will be sent, which is 'viber_service' for Viber Service.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### from

```ts
from: string;
```

The sender's identifier.

##### image

```ts
image: object;
```

The image content to be sent, including the URL and optional caption.

###### image.caption?

```ts
optional image.caption: string;
```

An optional caption for the image.

###### image.url

```ts
image.url: string;
```

The URL of the image to be sent.

##### message\_type

```ts
message_type: "image";
```

The type of the message, which is 'image' for an image message.

##### to

```ts
to: string;
```

The recipient's identifier.

##### viber\_service

```ts
viber_service: ViberService;
```

The Viber service configuration.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### ViberTextRequest

```ts
type ViberTextRequest = object;
```

Defined in: [messages/lib/types/Requests/ViberTextRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/ViberTextRequest.ts#L13)

Represents a request for sending a text message via the Viber Service channel.

#### Type declaration

##### channel

```ts
channel: "viber_service";
```

The channel through which the message will be sent, which is 'viber_service' for Viber Service.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### from

```ts
from: string;
```

The sender's identifier.

##### message\_type

```ts
message_type: "text";
```

The type of the message, which is 'text' for a text message.

##### text

```ts
text: string;
```

The text content of the message.

##### to

```ts
to: string;
```

The recipient's identifier.

##### viber\_service

```ts
viber_service: ViberService;
```

The Viber service configuration.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### ViberVideoRequest

```ts
type ViberVideoRequest = object;
```

Defined in: [messages/lib/types/Requests/ViberVideoRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/ViberVideoRequest.ts#L13)

Represents a request for sending a video message via the Viber Service channel.

#### Type declaration

##### channel

```ts
channel: "viber_service";
```

The channel through which the message will be sent, which is 'viber_service' for Viber Service.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### from

```ts
from: string;
```

The sender's identifier.

##### message\_type

```ts
message_type: "video";
```

The type of the message, which is 'video' for a video message.

##### to

```ts
to: string;
```

The recipient's identifier.

##### viber\_service

```ts
viber_service: ViberService;
```

The Viber service configuration.

##### video

```ts
video: object;
```

The video content of the message, including its URL and optional caption and thumbnail URL.

###### video.caption?

```ts
optional video.caption: string;
```

An optional caption for the video.

###### video.thumb\_url?

```ts
optional video.thumb_url: string;
```

An optional URL for the video's thumbnail.

###### video.url

```ts
video.url: string;
```

The URL of the video.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### WhatsAppAudioRequest

```ts
type WhatsAppAudioRequest = object;
```

Defined in: [messages/lib/types/Requests/WhatsAppAudioRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/WhatsAppAudioRequest.ts#L11)

Represents a request for sending an audio message via the WhatsApp channel.

#### Type declaration

##### audio

```ts
audio: object;
```

The audio content of the message, including its URL.

###### audio.url

```ts
audio.url: string;
```

The URL of the audio.

##### channel

```ts
channel: "whatsapp";
```

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### from

```ts
from: string;
```

The sender's identifier.

##### message\_type

```ts
message_type: "audio";
```

The type of the message, which is 'audio' for an audio message.

##### to

```ts
to: string;
```

The recipient's identifier.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### WhatsAppCustomRequest

```ts
type WhatsAppCustomRequest = object;
```

Defined in: [messages/lib/types/Requests/WhatsAppCustomRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/WhatsAppCustomRequest.ts#L11)

Represents a request for sending a custom message via the WhatsApp channel.

#### Type declaration

##### channel

```ts
channel: "whatsapp";
```

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### custom

```ts
custom: Record<string, unknown>;
```

The custom content of the message as a record of unknown type.

##### from

```ts
from: string;
```

The sender's identifier.

##### message\_type

```ts
message_type: "custom";
```

The type of the message, which is 'custom' for a custom message.

##### to

```ts
to: string;
```

The recipient's identifier.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### WhatsAppFileRequest

```ts
type WhatsAppFileRequest = object;
```

Defined in: [messages/lib/types/Requests/WhatsAppFileRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/WhatsAppFileRequest.ts#L11)

Represents a request for sending a file message via the WhatsApp channel.

#### Type declaration

##### channel

```ts
channel: "whatsapp";
```

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### file

```ts
file: object;
```

The file content of the message, including the URL of the file and an optional caption.

###### file.caption?

```ts
optional file.caption: string;
```

An optional caption for the file.

###### file.url

```ts
file.url: string;
```

The URL of the file to be sent.

##### from

```ts
from: string;
```

The sender's identifier.

##### message\_type

```ts
message_type: "file";
```

The type of the message, which is 'file' for a file message.

##### to

```ts
to: string;
```

The recipient's identifier.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### WhatsAppImageRequest

```ts
type WhatsAppImageRequest = object;
```

Defined in: [messages/lib/types/Requests/WhatsAppImageRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/WhatsAppImageRequest.ts#L11)

Represents a request for sending an image message via the WhatsApp channel.

#### Type declaration

##### channel

```ts
channel: "whatsapp";
```

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### from

```ts
from: string;
```

The sender's identifier.

##### image

```ts
image: object;
```

The image content of the message, including the URL of the image and an optional caption.

###### image.caption?

```ts
optional image.caption: string;
```

An optional caption for the image.

###### image.url

```ts
image.url: string;
```

The URL of the image to be sent.

##### message\_type

```ts
message_type: "image";
```

The type of the message, which is 'image' for an image message.

##### to

```ts
to: string;
```

The recipient's identifier.

##### ttl?

```ts
optional ttl: number;
```

The amount of time in seconds the message will live for

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### WhatsAppStickerIdRequest

```ts
type WhatsAppStickerIdRequest = object;
```

Defined in: [messages/lib/types/Requests/WhatsAppStickerIdRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/WhatsAppStickerIdRequest.ts#L11)

Represents a request for sending a sticker message via the WhatsApp channel using a sticker ID.

#### Type declaration

##### channel

```ts
channel: "whatsapp";
```

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### from

```ts
from: string;
```

The sender's identifier.

##### message\_type

```ts
message_type: "sticker";
```

The type of the message, which is 'sticker' for a sticker message.

##### sticker

```ts
sticker: object;
```

The sticker content of the message, including the sticker ID.

###### sticker.id

```ts
sticker.id: string;
```

The ID of the sticker to be sent.

##### to

```ts
to: string;
```

The recipient's identifier.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### WhatsAppStickerUrlRequest

```ts
type WhatsAppStickerUrlRequest = object;
```

Defined in: [messages/lib/types/Requests/WhatsAppStickerUrlRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/WhatsAppStickerUrlRequest.ts#L11)

Represents a request for sending a sticker message via the WhatsApp channel using a sticker URL.

#### Type declaration

##### channel

```ts
channel: "whatsapp";
```

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### from

```ts
from: string;
```

The sender's identifier.

##### message\_type

```ts
message_type: "sticker";
```

The type of the message, which is 'sticker' for a sticker message.

##### sticker

```ts
sticker: object;
```

The sticker content of the message, including the sticker URL.

###### sticker.url

```ts
sticker.url: string;
```

The URL of the sticker to be sent.

##### to

```ts
to: string;
```

The recipient's identifier.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### WhatsAppTemplateRequest

```ts
type WhatsAppTemplateRequest = object;
```

Defined in: [messages/lib/types/Requests/WhatsAppTemplateRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/WhatsAppTemplateRequest.ts#L13)

Represents a request for sending a template message via the WhatsApp channel.

#### Type declaration

##### channel

```ts
channel: "whatsapp";
```

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### from

```ts
from: string;
```

The sender's identifier.

##### message\_type

```ts
message_type: "template";
```

The type of the message, which is 'template' for a template message.

##### template

```ts
template: WhatsAppTemplateType;
```

The template content of the message, including the template type.

##### to

```ts
to: string;
```

The recipient's identifier.

##### whatsapp

```ts
whatsapp: WhatsAppPolicyType;
```

The policy and locale settings for sending the WhatsApp template message.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### WhatsAppTextRequest

```ts
type WhatsAppTextRequest = object;
```

Defined in: [messages/lib/types/Requests/WhatsAppTextRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/WhatsAppTextRequest.ts#L11)

Represents a request for sending a text message via the WhatsApp channel.

#### Type declaration

##### channel

```ts
channel: "whatsapp";
```

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### from

```ts
from: string;
```

The sender's identifier.

##### message\_type

```ts
message_type: "text";
```

The type of the message, which is 'text' for a text message.

##### text

```ts
text: string;
```

The text content of the message.

##### to

```ts
to: string;
```

The recipient's identifier.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### WhatsAppVideoRequest

```ts
type WhatsAppVideoRequest = object;
```

Defined in: [messages/lib/types/Requests/WhatsAppVideoRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/messages/lib/types/Requests/WhatsAppVideoRequest.ts#L11)

Represents a request for sending a video message via the WhatsApp channel.

#### Type declaration

##### channel

```ts
channel: "whatsapp";
```

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

```ts
client_ref: string;
```

A client-defined reference string for the message.

##### from

```ts
from: string;
```

The sender's identifier.

##### message\_type

```ts
message_type: "video";
```

The type of the message, which is 'video' for a video message.

##### to

```ts
to: string;
```

The recipient's identifier.

##### video

```ts
video: object;
```

The video content of the message, including the URL and an optional caption.

###### video.caption?

```ts
optional video.caption: string;
```

An optional caption for the video.

###### video.url

```ts
video.url: string;
```

The URL of the video.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.
