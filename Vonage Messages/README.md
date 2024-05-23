**Vonage Messages** • **Docs**

***

[Documentation](../README.md) / Vonage Messages

# Vonage Messages SDK for Node.js

![GitHub Workflow Status (branch)](https://img.shields.io/github/actions/workflow/status/Vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/github/v/release/vonage/vonage-node-sdk?logo=npm&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/server-sdk?label=License&style=flat-square)](../../LICENSE.TXT)

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage Messages SDK for Node.js for use with [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free][signup] at vonage.com.

For full API documentation refer to [developer.nexmo.com](https://developer.nexmo.com/).

If you are updating from V2 to V3, please check the migration guide found [here](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/messages/v2_TO_v3_MIGRATION_GUIDE.md)

* [Installation](#installation)
* [Usage](#usage)
* [Promises](#promises)

## Installation

We recommend using this SDK as part of the overall [`@vonage/server-sdk` package](https://github.com/vonage/vonage-node-sdk). Please see the main package for installation.

You can also use this SDK standalone if you only need access to just the Messages API.

### With NPM

```bash
npm install @vonage/messages
```

### With Yarn

```bash
yarn add @vonage/messages
```

## Usage

### As part of the Vonage Server SDK

If you are using this SDK as part of the Vonage Server SDK, you can access it as the `messages` property off of the client that you instantiate.

```js
const {Vonage} = require('@vonage/server-sdk');
const { Auth, AlgorithmTypes } = require('@vonage/auth');
const { SMS } = require('@vonage/messages');

const vonage = new Vonage(new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET,
  applicationId: APP_ID,
  privateKey: PRIVATE_KEY_PATH,
  signature: {
    secret: 'ABCDE',
    algorithm: AlgorithmTypes.md5hash,
  },
}), options);

vonage.messages.send(new SMS({
  to: TO_NUMBER,
  from: FROM_NUMBER,
  text: MESSAGE
}));
```

### Standalone

The SDK can be used standalone from the main [Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk)
if you only need to use the Messages API. All you need to do
is `require('@vonage/messages')`, and use the returned object to create your own
client.

```js
const {Auth} = require('@vonage/auth');
const {Messages} = require('@vonage/messages');

const messagesClient = new Messages(new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET,
  applicationId: APP_ID,
  privateKey: PRIVATE_KEY_PATH,
}), options);
```

## Promises

Most methods that interact with the Vonage API uses Promises. You can either resolve these yourself, or use `await` to
wait for a response.

```js
const resp = await messagesClient.send(new SMS({
  to: TO_NUMBER,
  from: FROM_NUMBER,
  text: MESSAGE
}));

messagesClient.send(new SMS({
  to: TO_NUMBER,
  from: FROM_NUMBER:
  text: MESSAGE
}))
  .then(resp => console.log(resp))
  .catch(err => console.error(err));
```

## Testing

Run:

```bash
npm run test
```

[signup]: https://dashboard.nexmo.com/sign-up?utm_source=DEV_REL&utm_medium=github&utm_campaign=node-server-sdk

[license]: ../../LICENSE.txt

## Other

### Channels

#### Enumeration Members

##### MESSENGER

> **MESSENGER**: `"messenger"`

###### Source

[messages/lib/enums/Channels.ts:2](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Channels.ts#L2)

##### MMS

> **MMS**: `"mms"`

###### Source

[messages/lib/enums/Channels.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Channels.ts#L3)

##### SMS

> **SMS**: `"sms"`

###### Source

[messages/lib/enums/Channels.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Channels.ts#L4)

##### VIBER

> **VIBER**: `"viber_service"`

###### Source

[messages/lib/enums/Channels.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Channels.ts#L6)

##### WHATSAPP

> **WHATSAPP**: `"whatsapp"`

###### Source

[messages/lib/enums/Channels.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Channels.ts#L5)

***

### MessengerCategory

Enum representing categories for Facebook Messenger messages.

#### Enumeration Members

##### MESSAGE\_TAG

> **MESSAGE\_TAG**: `"message_tag"`

Represents a message tag message category.

###### Source

[messages/lib/enums/Messenger/MessengerCategory.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Messenger/MessengerCategory.ts#L20)

##### RESPONSE

> **RESPONSE**: `"response"`

Represents a response message category.

###### Source

[messages/lib/enums/Messenger/MessengerCategory.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Messenger/MessengerCategory.ts#L10)

##### UPDATE

> **UPDATE**: `"update"`

Represents an update message category.

###### Source

[messages/lib/enums/Messenger/MessengerCategory.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Messenger/MessengerCategory.ts#L15)

***

### MessengerTags

Enum representing message tags for Facebook Messenger messages.

These tags are used to categorize the purpose and relevance of the message.

#### Enumeration Members

##### ACCOUNT\_UPDATE

> **ACCOUNT\_UPDATE**: `"ACCOUNT_UPDATE"`

Represents an account update message tag.

###### Source

[messages/lib/enums/Messenger/MessengerTags.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Messenger/MessengerTags.ts#L22)

##### APPOINTMENT\_UPDATE

> **APPOINTMENT\_UPDATE**: `"APPOINTMENT_UPDATE"`

Represents an appointment update message tag.

###### Source

[messages/lib/enums/Messenger/MessengerTags.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Messenger/MessengerTags.ts#L47)

##### CONFIRMED\_EVENT\_UPDATE

> **CONFIRMED\_EVENT\_UPDATE**: `"CONFIRMED_EVENT_UPDATE"`

Represents a confirmed event update message tag.

###### Source

[messages/lib/enums/Messenger/MessengerTags.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Messenger/MessengerTags.ts#L12)

##### FEATURE\_FUNCTIONALITY\_UPDATE

> **FEATURE\_FUNCTIONALITY\_UPDATE**: `"FEATURE_FUNCTIONALITY_UPDATE"`

Represents a feature functionality update message tag.

###### Source

[messages/lib/enums/Messenger/MessengerTags.ts:62](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Messenger/MessengerTags.ts#L62)

##### GAME\_EVENT

> **GAME\_EVENT**: `"GAME_EVENT"`

Represents a game event message tag.

###### Source

[messages/lib/enums/Messenger/MessengerTags.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Messenger/MessengerTags.ts#L52)

##### HUMAN\_AGENT

> **HUMAN\_AGENT**: `"HUMAN_AGENT"`

Represents a message tag for human agent communication.

###### Source

[messages/lib/enums/Messenger/MessengerTags.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Messenger/MessengerTags.ts#L27)

##### ISSUE\_RESOLUTION

> **ISSUE\_RESOLUTION**: `"ISSUE_RESOLUTION"`

Represents a message tag for issue resolution.

###### Source

[messages/lib/enums/Messenger/MessengerTags.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Messenger/MessengerTags.ts#L42)

##### PAYMENT\_UPDATE

> **PAYMENT\_UPDATE**: `"PAYMENT_UPDATE"`

Represents a payment update message tag.

###### Source

[messages/lib/enums/Messenger/MessengerTags.ts:72](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Messenger/MessengerTags.ts#L72)

##### PERSONAL\_FINANCE\_UPDATE

> **PERSONAL\_FINANCE\_UPDATE**: `"PERSONAL_FINANCE_UPDATE"`

Represents a personal finance update message tag.

###### Source

[messages/lib/enums/Messenger/MessengerTags.ts:77](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Messenger/MessengerTags.ts#L77)

##### POST\_PURCHASE\_UPDATE

> **POST\_PURCHASE\_UPDATE**: `"POST_PURCHASE_UPDATE"`

Represents a post-purchase update message tag.

###### Source

[messages/lib/enums/Messenger/MessengerTags.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Messenger/MessengerTags.ts#L17)

##### RESERVATION\_UPDATE

> **RESERVATION\_UPDATE**: `"RESERVATION_UPDATE"`

Represents a reservation update message tag.

###### Source

[messages/lib/enums/Messenger/MessengerTags.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Messenger/MessengerTags.ts#L37)

##### SHIPPING\_UPDATE

> **SHIPPING\_UPDATE**: `"SHIPPING_UPDATE"`

Represents a shipping update message tag.

###### Source

[messages/lib/enums/Messenger/MessengerTags.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Messenger/MessengerTags.ts#L32)

##### TICKET\_UPDATE

> **TICKET\_UPDATE**: `"TICKET_UPDATE"`

Represents a ticket update message tag.

###### Source

[messages/lib/enums/Messenger/MessengerTags.ts:67](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Messenger/MessengerTags.ts#L67)

##### TRANSPORTATION\_UPDATE

> **TRANSPORTATION\_UPDATE**: `"TRANSPORTATION_UPDATE"`

Represents a transportation update message tag.

###### Source

[messages/lib/enums/Messenger/MessengerTags.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Messenger/MessengerTags.ts#L57)

***

### ViberCategory

Enum representing message categories for Viber messages.

These categories are used to classify the type and purpose of Viber messages.

#### Enumeration Members

##### PROMOTION

> **PROMOTION**: `"promotion"`

Represents the promotion message category.

###### Source

[messages/lib/enums/Viber/ViberCategory.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Viber/ViberCategory.ts#L17)

##### TRANSACTION

> **TRANSACTION**: `"transaction"`

Represents the transaction message category.

###### Source

[messages/lib/enums/Viber/ViberCategory.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/Viber/ViberCategory.ts#L12)

***

### WhatsAppLanguageCode

Enum representing language codes for WhatsApp messages.

These language codes are used to specify the language of WhatsApp messages.

#### Enumeration Members

##### AFRIKAANS

> **AFRIKAANS**: `"af"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L9)

##### ALBANIAN

> **ALBANIAN**: `"sq"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L10)

##### ARABIC

> **ARABIC**: `"ar"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L11)

##### AZERBAIJANI

> **AZERBAIJANI**: `"az"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L12)

##### BENGALI

> **BENGALI**: `"bn"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L13)

##### BULGARIAN

> **BULGARIAN**: `"bg"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L14)

##### CATALAN

> **CATALAN**: `"ca"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L15)

##### CHINESE\_CHN

> **CHINESE\_CHN**: `"zh_CN"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L16)

##### CHINESE\_HKG

> **CHINESE\_HKG**: `"zh_HK"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L17)

##### CHINESE\_TAI

> **CHINESE\_TAI**: `"zh_TW"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L18)

##### CROATIAN

> **CROATIAN**: `"hr"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L19)

##### CZECH

> **CZECH**: `"cs"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L20)

##### DANISH

> **DANISH**: `"da"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L21)

##### DUTCH

> **DUTCH**: `"nl"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L22)

##### ENGLISH

> **ENGLISH**: `"en"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L23)

##### ENGLISH\_UK

> **ENGLISH\_UK**: `"en_GB"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L24)

##### ENGLISH\_US

> **ENGLISH\_US**: `"en_US"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L25)

##### ESTONIAN

> **ESTONIAN**: `"et"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:26](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L26)

##### FILIPINO

> **FILIPINO**: `"fil"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L27)

##### FINNISH

> **FINNISH**: `"fi"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L28)

##### FRENCH

> **FRENCH**: `"fr"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L29)

##### GEORGIAN

> **GEORGIAN**: `"ka"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L30)

##### GERMAN

> **GERMAN**: `"de"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L31)

##### GREEK

> **GREEK**: `"el"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L32)

##### GUJARATI

> **GUJARATI**: `"gu"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L33)

##### HAUSA

> **HAUSA**: `"ha"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L34)

##### HEBREW

> **HEBREW**: `"he"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L35)

##### HINDI

> **HINDI**: `"hi"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L36)

##### HUNGARIAN

> **HUNGARIAN**: `"hu"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L37)

##### INDONESIAN

> **INDONESIAN**: `"id"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L38)

##### IRISH

> **IRISH**: `"ga"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L39)

##### ITALIAN

> **ITALIAN**: `"it"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L40)

##### JAPANESE

> **JAPANESE**: `"ja"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:41](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L41)

##### KANNADA

> **KANNADA**: `"kn"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L42)

##### KAZAKH

> **KAZAKH**: `"kk"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L43)

##### KINYARWANDA

> **KINYARWANDA**: `"rw_RW"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L44)

##### KOREAN

> **KOREAN**: `"ko"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L45)

##### KYRGYZ\_KYRGYZSTAN

> **KYRGYZ\_KYRGYZSTAN**: `"ky_KG"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:46](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L46)

##### LAO

> **LAO**: `"lo"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L47)

##### LATVIAN

> **LATVIAN**: `"lv"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L48)

##### LITHUANIAN

> **LITHUANIAN**: `"lt"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L49)

##### MACEDONIAN

> **MACEDONIAN**: `"mk"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:50](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L50)

##### MALAY

> **MALAY**: `"ms"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:51](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L51)

##### MALAYALAM

> **MALAYALAM**: `"ml"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L52)

##### MARATHI

> **MARATHI**: `"mr"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L53)

##### NORWEGIAN

> **NORWEGIAN**: `"nb"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L54)

##### PERSIAN

> **PERSIAN**: `"fa"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:55](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L55)

##### POLISH

> **POLISH**: `"pl"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:56](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L56)

##### PORTUGUESE\_BR

> **PORTUGUESE\_BR**: `"pt_BR"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L57)

##### PORTUGUESE\_POR

> **PORTUGUESE\_POR**: `"pt_PT"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L58)

##### PUNJABI

> **PUNJABI**: `"pa"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:59](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L59)

##### ROMANIAN

> **ROMANIAN**: `"ro"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L60)

##### RUSSIAN

> **RUSSIAN**: `"ru"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L61)

##### SERBIAN

> **SERBIAN**: `"sr"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:62](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L62)

##### SLOVAK

> **SLOVAK**: `"sk"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L63)

##### SLOVENIAN

> **SLOVENIAN**: `"sl"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:64](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L64)

##### SPANISH

> **SPANISH**: `"es"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:65](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L65)

##### SPANISH\_ARG

> **SPANISH\_ARG**: `"es_AR"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:66](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L66)

##### SPANISH\_MEX

> **SPANISH\_MEX**: `"es_MX"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L68)

##### SPANISH\_SPA

> **SPANISH\_SPA**: `"es_ES"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:67](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L67)

##### SWAHILI

> **SWAHILI**: `"sw"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:69](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L69)

##### SWEDISH

> **SWEDISH**: `"sv"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:70](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L70)

##### TAMIL

> **TAMIL**: `"ta"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:71](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L71)

##### TELUGU

> **TELUGU**: `"te"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:72](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L72)

##### THAI

> **THAI**: `"th"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L73)

##### TURKISH

> **TURKISH**: `"tr"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:74](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L74)

##### UKRAINIAN

> **UKRAINIAN**: `"uk"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:75](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L75)

##### URDU

> **URDU**: `"ur"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:76](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L76)

##### UZBEK

> **UZBEK**: `"uz"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:77](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L77)

##### VIETNAMESE

> **VIETNAMESE**: `"vi"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L78)

##### ZULU

> **ZULU**: `"zu"`

###### Source

[messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts:79](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/enums/WhatsApp/WhatsAppLanguageCodes.ts#L79)

***

### `abstract` AbstractAudioMessage

An abstract base class for audio messages.

#### Extends

- [`AbstractMessage`](README.md#abstractmessage)

#### Extended by

- [`MMSAudio`](README.md#mmsaudio)
- [`MessengerAudio`](README.md#messengeraudio)
- [`WhatsAppAudio`](README.md#whatsappaudio)

#### Implements

- [`MessageParamsAudio`](README.md#messageparamsaudio)

#### Constructors

##### new AbstractAudioMessage()

> **new AbstractAudioMessage**(`params`): [`AbstractAudioMessage`](README.md#abstractaudiomessage)

Constructs a new `AbstractAudioMessage` instance.

###### Parameters

• **params**: [`MessageParamsAudio`](README.md#messageparamsaudio)

The parameters for creating an audio message.

###### Returns

[`AbstractAudioMessage`](README.md#abstractaudiomessage)

###### Overrides

[`AbstractMessage`](README.md#abstractmessage).[`constructor`](README.md#constructors-26)

###### Source

[messages/lib/classes/AbstractAudioMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractAudioMessage.ts#L20)

#### Properties

##### audio

> **audio**: [`MessageAudioType`](README.md#messageaudiotype)

###### Implementation of

`MessageParamsAudio.audio`

###### Source

[messages/lib/classes/AbstractAudioMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractAudioMessage.ts#L13)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`MessageParamsAudio.clientRef`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`clientRef`](README.md#clientref-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`MessageParamsAudio.from`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`from`](README.md#from-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"audio"`

###### Source

[messages/lib/classes/AbstractAudioMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractAudioMessage.ts#L12)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`MessageParamsAudio.to`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`to`](README.md#to-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`MessageParamsAudio.webhookUrl`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookUrl`](README.md#webhookurl-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`MessageParamsAudio.webhookVersion`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookVersion`](README.md#webhookversion-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### `abstract` AbstractFileMessage

An abstract base class for file messages.

#### Extends

- [`AbstractMessage`](README.md#abstractmessage)

#### Extended by

- [`MessengerFile`](README.md#messengerfile)
- [`ViberFile`](README.md#viberfile)
- [`WhatsAppFile`](README.md#whatsappfile)

#### Implements

- [`MessageParamsFile`](README.md#messageparamsfile)

#### Constructors

##### new AbstractFileMessage()

> `protected` **new AbstractFileMessage**(`params`): [`AbstractFileMessage`](README.md#abstractfilemessage)

Constructs a new `AbstractFileMessage` instance.

###### Parameters

• **params**: [`MessageParamsFile`](README.md#messageparamsfile)

The parameters for creating a file message.

###### Returns

[`AbstractFileMessage`](README.md#abstractfilemessage)

###### Overrides

[`AbstractMessage`](README.md#abstractmessage).[`constructor`](README.md#constructors-26)

###### Source

[messages/lib/classes/AbstractFileMessage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractFileMessage.ts#L19)

#### Properties

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`MessageParamsFile.clientRef`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`clientRef`](README.md#clientref-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### file

> **file**: [`MessageFileType`](README.md#messagefiletype)

###### Implementation of

`MessageParamsFile.file`

###### Source

[messages/lib/classes/AbstractFileMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractFileMessage.ts#L12)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`MessageParamsFile.from`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`from`](README.md#from-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"file"`

###### Source

[messages/lib/classes/AbstractFileMessage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractFileMessage.ts#L11)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`MessageParamsFile.to`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`to`](README.md#to-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`MessageParamsFile.webhookUrl`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookUrl`](README.md#webhookurl-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`MessageParamsFile.webhookVersion`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookVersion`](README.md#webhookversion-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### `abstract` AbstractImageMessage

An abstract base class for image messages.

#### Extends

- [`AbstractMessage`](README.md#abstractmessage)

#### Extended by

- [`MMSImage`](README.md#mmsimage)
- [`MessengerImage`](README.md#messengerimage)
- [`ViberImage`](README.md#viberimage)
- [`WhatsAppImage`](README.md#whatsappimage)

#### Implements

- [`MessageParamsImage`](README.md#messageparamsimage)

#### Constructors

##### new AbstractImageMessage()

> **new AbstractImageMessage**(`params`): [`AbstractImageMessage`](README.md#abstractimagemessage)

Constructs a new `AbstractImageMessage` instance.

###### Parameters

• **params**: [`MessageParamsImage`](README.md#messageparamsimage)

The parameters for creating an image message.

###### Returns

[`AbstractImageMessage`](README.md#abstractimagemessage)

###### Overrides

[`AbstractMessage`](README.md#abstractmessage).[`constructor`](README.md#constructors-26)

###### Source

[messages/lib/classes/AbstractImageMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractImageMessage.ts#L20)

#### Properties

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`MessageParamsImage.clientRef`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`clientRef`](README.md#clientref-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`MessageParamsImage.from`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`from`](README.md#from-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### image

> **image**: [`MessageImageType`](README.md#messageimagetype)

###### Implementation of

`MessageParamsImage.image`

###### Source

[messages/lib/classes/AbstractImageMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractImageMessage.ts#L13)

##### messageType

> **messageType**: `"image"`

###### Source

[messages/lib/classes/AbstractImageMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractImageMessage.ts#L12)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`MessageParamsImage.to`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`to`](README.md#to-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`MessageParamsImage.webhookUrl`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookUrl`](README.md#webhookurl-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`MessageParamsImage.webhookVersion`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookVersion`](README.md#webhookversion-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### `abstract` AbstractMessage

An abstract base class for message objects.

#### Extended by

- [`AbstractAudioMessage`](README.md#abstractaudiomessage)
- [`AbstractFileMessage`](README.md#abstractfilemessage)
- [`AbstractImageMessage`](README.md#abstractimagemessage)
- [`AbstractTextMessage`](README.md#abstracttextmessage)
- [`AbstractVcardMessage`](README.md#abstractvcardmessage)
- [`AbstractVideoMessage`](README.md#abstractvideomessage)
- [`WhatsAppCustom`](README.md#whatsappcustom)
- [`WhatsAppSticker`](README.md#whatsappsticker)
- [`WhatsAppTemplate`](README.md#whatsapptemplate)

#### Implements

- [`MessageParams`](README.md#messageparams)

#### Constructors

##### new AbstractMessage()

> **new AbstractMessage**(`params`): [`AbstractMessage`](README.md#abstractmessage)

Constructs a new `AbstractMessage` instance.

###### Parameters

• **params**: [`MessageParams`](README.md#messageparams)

The parameters for creating a message.

###### Returns

[`AbstractMessage`](README.md#abstractmessage)

###### Source

[messages/lib/classes/AbstractMessage.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L43)

#### Properties

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`MessageParams.clientRef`

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`MessageParams.from`

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`MessageParams.to`

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`MessageParams.webhookUrl`

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`MessageParams.webhookVersion`

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### `abstract` AbstractTextMessage

An abstract base class for text message objects.

#### Extends

- [`AbstractMessage`](README.md#abstractmessage)

#### Extended by

- [`MessengerText`](README.md#messengertext)
- [`SMS`](README.md#sms)
- [`ViberText`](README.md#vibertext)
- [`WhatsAppText`](README.md#whatsapptext)

#### Implements

- [`MessageParamsText`](README.md#messageparamstext)

#### Constructors

##### new AbstractTextMessage()

> **new AbstractTextMessage**(`params`): [`AbstractTextMessage`](README.md#abstracttextmessage)

Constructs a new `AbstractTextMessage` instance for text messages.

###### Parameters

• **params**: [`MessageParamsText`](README.md#messageparamstext)

The parameters for creating a text message.

###### Returns

[`AbstractTextMessage`](README.md#abstracttextmessage)

###### Overrides

[`AbstractMessage`](README.md#abstractmessage).[`constructor`](README.md#constructors-26)

###### Source

[messages/lib/classes/AbstractTextMessage.ts:26](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractTextMessage.ts#L26)

#### Properties

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`MessageParamsText.clientRef`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`clientRef`](README.md#clientref-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`MessageParamsText.from`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`from`](README.md#from-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"text"`

The type of message, which is 'text' for text messages.

###### Source

[messages/lib/classes/AbstractTextMessage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractTextMessage.ts#L14)

##### text

> **text**: `string`

The text content of the message.

###### Implementation of

`MessageParamsText.text`

###### Source

[messages/lib/classes/AbstractTextMessage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractTextMessage.ts#L19)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`MessageParamsText.to`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`to`](README.md#to-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`MessageParamsText.webhookUrl`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookUrl`](README.md#webhookurl-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`MessageParamsText.webhookVersion`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookVersion`](README.md#webhookversion-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### `abstract` AbstractVcardMessage

An abstract base class for vCard (contact card) message objects.

#### Extends

- [`AbstractMessage`](README.md#abstractmessage)

#### Extended by

- [`MMSVcard`](README.md#mmsvcard)

#### Implements

- [`MessageParamsVcard`](README.md#messageparamsvcard)

#### Constructors

##### new AbstractVcardMessage()

> **new AbstractVcardMessage**(`params`): [`AbstractVcardMessage`](README.md#abstractvcardmessage)

Constructs a new `AbstractVcardMessage` instance for vCard messages.

###### Parameters

• **params**: [`MessageParamsVcard`](README.md#messageparamsvcard)

The parameters for creating a vCard message.

###### Returns

[`AbstractVcardMessage`](README.md#abstractvcardmessage)

###### Overrides

[`AbstractMessage`](README.md#abstractmessage).[`constructor`](README.md#constructors-26)

###### Source

[messages/lib/classes/AbstractVcardMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractVcardMessage.ts#L27)

#### Properties

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`MessageParamsVcard.clientRef`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`clientRef`](README.md#clientref-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`MessageParamsVcard.from`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`from`](README.md#from-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"vcard"`

The type of message, which is 'vcard' for vCard messages.

###### Source

[messages/lib/classes/AbstractVcardMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractVcardMessage.ts#L15)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`MessageParamsVcard.to`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`to`](README.md#to-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### vcard

> **vcard**: [`MessageVcardType`](README.md#messagevcardtype)

The vCard (contact card) content of the message.

###### Implementation of

`MessageParamsVcard.vcard`

###### Source

[messages/lib/classes/AbstractVcardMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractVcardMessage.ts#L20)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`MessageParamsVcard.webhookUrl`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookUrl`](README.md#webhookurl-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`MessageParamsVcard.webhookVersion`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookVersion`](README.md#webhookversion-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### `abstract` AbstractVideoMessage

An abstract base class for video message objects.

#### Extends

- [`AbstractMessage`](README.md#abstractmessage)

#### Extended by

- [`MMSVideo`](README.md#mmsvideo)
- [`MessengerVideo`](README.md#messengervideo)
- [`ViberVideo`](README.md#vibervideo)
- [`WhatsAppVideo`](README.md#whatsappvideo)

#### Implements

- [`MessageParamsVideo`](README.md#messageparamsvideo)

#### Constructors

##### new AbstractVideoMessage()

> **new AbstractVideoMessage**(`params`): [`AbstractVideoMessage`](README.md#abstractvideomessage)

Constructs a new `AbstractVideoMessage` instance for video messages.

###### Parameters

• **params**: [`MessageParamsVideo`](README.md#messageparamsvideo)

The parameters for creating a video message.

###### Returns

[`AbstractVideoMessage`](README.md#abstractvideomessage)

###### Overrides

[`AbstractMessage`](README.md#abstractmessage).[`constructor`](README.md#constructors-26)

###### Source

[messages/lib/classes/AbstractVideoMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractVideoMessage.ts#L27)

#### Properties

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`MessageParamsVideo.clientRef`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`clientRef`](README.md#clientref-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`MessageParamsVideo.from`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`from`](README.md#from-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"video"`

The type of message, which is 'video' for video messages.

###### Source

[messages/lib/classes/AbstractVideoMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractVideoMessage.ts#L15)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`MessageParamsVideo.to`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`to`](README.md#to-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### video

> **video**: [`MessageVideoType`](README.md#messagevideotype)

The video content of the message.

###### Implementation of

`MessageParamsVideo.video`

###### Source

[messages/lib/classes/AbstractVideoMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractVideoMessage.ts#L20)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`MessageParamsVideo.webhookUrl`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookUrl`](README.md#webhookurl-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`MessageParamsVideo.webhookVersion`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookVersion`](README.md#webhookversion-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### MMSAudio

Represents an audio message for the MMS channel.

#### Extends

- [`AbstractAudioMessage`](README.md#abstractaudiomessage)

#### Implements

- [`MessageParamsAudio`](README.md#messageparamsaudio)

#### Constructors

##### new MMSAudio()

> **new MMSAudio**(`params`): [`MMSAudio`](README.md#mmsaudio)

Send an MMS audio message.

###### Parameters

• **params**: [`MessageParamsAudio`](README.md#messageparamsaudio)

The parameters for creating the audio message.

###### Returns

[`MMSAudio`](README.md#mmsaudio)

###### Overrides

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`constructor`](README.md#constructors-23)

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

###### Source

[messages/lib/classes/MMS/MMSAudio.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/MMS/MMSAudio.ts#L36)

#### Properties

##### audio

> **audio**: [`MessageAudioType`](README.md#messageaudiotype)

###### Implementation of

`MessageParamsAudio.audio`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`audio`](README.md#audio-6)

###### Source

[messages/lib/classes/AbstractAudioMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractAudioMessage.ts#L13)

##### channel

> **channel**: `"mms"`

###### Source

[messages/lib/classes/MMS/MMSAudio.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/MMS/MMSAudio.ts#L13)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`MessageParamsAudio.clientRef`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`clientRef`](README.md#clientref-22)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`MessageParamsAudio.from`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`from`](README.md#from-45)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"audio"`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`messageType`](README.md#messagetype-22)

###### Source

[messages/lib/classes/AbstractAudioMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractAudioMessage.ts#L12)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`MessageParamsAudio.to`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`to`](README.md#to-45)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`MessageParamsAudio.webhookUrl`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`webhookUrl`](README.md#webhookurl-22)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`MessageParamsAudio.webhookVersion`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`webhookVersion`](README.md#webhookversion-22)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### MMSImage

Represents an image message for the MMS channel.

#### Extends

- [`AbstractImageMessage`](README.md#abstractimagemessage)

#### Implements

- [`MessageParamsImage`](README.md#messageparamsimage)

#### Constructors

##### new MMSImage()

> **new MMSImage**(`params`): [`MMSImage`](README.md#mmsimage)

Send an MMS image message.

###### Parameters

• **params**: [`MessageParamsImage`](README.md#messageparamsimage)

The parameters for creating the image message.

###### Returns

[`MMSImage`](README.md#mmsimage)

###### Overrides

[`AbstractImageMessage`](README.md#abstractimagemessage).[`constructor`](README.md#constructors-25)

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

###### Source

[messages/lib/classes/MMS/MMSImage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/MMS/MMSImage.ts#L36)

#### Properties

##### channel

> **channel**: `"mms"`

###### Source

[messages/lib/classes/MMS/MMSImage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/MMS/MMSImage.ts#L13)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`MessageParamsImage.clientRef`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`clientRef`](README.md#clientref-24)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`MessageParamsImage.from`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`from`](README.md#from-47)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### image

> **image**: [`MessageImageType`](README.md#messageimagetype)

###### Implementation of

`MessageParamsImage.image`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`image`](README.md#image-8)

###### Source

[messages/lib/classes/AbstractImageMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractImageMessage.ts#L13)

##### messageType

> **messageType**: `"image"`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`messageType`](README.md#messagetype-24)

###### Source

[messages/lib/classes/AbstractImageMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractImageMessage.ts#L12)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`MessageParamsImage.to`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`to`](README.md#to-47)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`MessageParamsImage.webhookUrl`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`webhookUrl`](README.md#webhookurl-24)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`MessageParamsImage.webhookVersion`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`webhookVersion`](README.md#webhookversion-24)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### MMSVcard

Represents a vCard message for the MMS channel.

#### Extends

- [`AbstractVcardMessage`](README.md#abstractvcardmessage)

#### Implements

- [`MessageParamsVcard`](README.md#messageparamsvcard)

#### Constructors

##### new MMSVcard()

> **new MMSVcard**(`params`): [`MMSVcard`](README.md#mmsvcard)

Send an MMS vCard message.

###### Parameters

• **params**: [`MessageParamsVcard`](README.md#messageparamsvcard)

The parameters for creating the vCard message.

###### Returns

[`MMSVcard`](README.md#mmsvcard)

###### Overrides

[`AbstractVcardMessage`](README.md#abstractvcardmessage).[`constructor`](README.md#constructors-28)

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

###### Source

[messages/lib/classes/MMS/MMSVcard.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/MMS/MMSVcard.ts#L36)

#### Properties

##### channel

> **channel**: `"mms"`

###### Source

[messages/lib/classes/MMS/MMSVcard.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/MMS/MMSVcard.ts#L13)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`MessageParamsVcard.clientRef`

###### Inherited from

[`AbstractVcardMessage`](README.md#abstractvcardmessage).[`clientRef`](README.md#clientref-27)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`MessageParamsVcard.from`

###### Inherited from

[`AbstractVcardMessage`](README.md#abstractvcardmessage).[`from`](README.md#from-50)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"vcard"`

The type of message, which is 'vcard' for vCard messages.

###### Inherited from

[`AbstractVcardMessage`](README.md#abstractvcardmessage).[`messageType`](README.md#messagetype-26)

###### Source

[messages/lib/classes/AbstractVcardMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractVcardMessage.ts#L15)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`MessageParamsVcard.to`

###### Inherited from

[`AbstractVcardMessage`](README.md#abstractvcardmessage).[`to`](README.md#to-50)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### vcard

> **vcard**: [`MessageVcardType`](README.md#messagevcardtype)

The vCard (contact card) content of the message.

###### Implementation of

`MessageParamsVcard.vcard`

###### Inherited from

[`AbstractVcardMessage`](README.md#abstractvcardmessage).[`vcard`](README.md#vcard-2)

###### Source

[messages/lib/classes/AbstractVcardMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractVcardMessage.ts#L20)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`MessageParamsVcard.webhookUrl`

###### Inherited from

[`AbstractVcardMessage`](README.md#abstractvcardmessage).[`webhookUrl`](README.md#webhookurl-27)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`MessageParamsVcard.webhookVersion`

###### Inherited from

[`AbstractVcardMessage`](README.md#abstractvcardmessage).[`webhookVersion`](README.md#webhookversion-27)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### MMSVideo

Represents a video message for the MMS channel.

#### Extends

- [`AbstractVideoMessage`](README.md#abstractvideomessage)

#### Implements

- [`MessageParamsVideo`](README.md#messageparamsvideo)

#### Constructors

##### new MMSVideo()

> **new MMSVideo**(`params`): [`MMSVideo`](README.md#mmsvideo)

Send an MMS video message.

###### Parameters

• **params**: [`MessageParamsVideo`](README.md#messageparamsvideo)

The parameters for creating the video message.

###### Returns

[`MMSVideo`](README.md#mmsvideo)

###### Overrides

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`constructor`](README.md#constructors-29)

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

###### Source

[messages/lib/classes/MMS/MMSVideo.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/MMS/MMSVideo.ts#L35)

#### Properties

##### channel

> **channel**: `"mms"`

###### Source

[messages/lib/classes/MMS/MMSVideo.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/MMS/MMSVideo.ts#L13)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`MessageParamsVideo.clientRef`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`clientRef`](README.md#clientref-28)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`MessageParamsVideo.from`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`from`](README.md#from-51)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"video"`

The type of message, which is 'video' for video messages.

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`messageType`](README.md#messagetype-27)

###### Source

[messages/lib/classes/AbstractVideoMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractVideoMessage.ts#L15)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`MessageParamsVideo.to`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`to`](README.md#to-51)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### video

> **video**: [`MessageVideoType`](README.md#messagevideotype)

The video content of the message.

###### Implementation of

`MessageParamsVideo.video`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`video`](README.md#video-8)

###### Source

[messages/lib/classes/AbstractVideoMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractVideoMessage.ts#L20)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`MessageParamsVideo.webhookUrl`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`webhookUrl`](README.md#webhookurl-28)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`MessageParamsVideo.webhookVersion`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`webhookVersion`](README.md#webhookversion-28)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### Messages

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

- [`Client`](../Vonage%20Server%20Client/README.md#client)

#### Constructors

##### new Messages()

> **new Messages**(`credentials`, `options`?): [`Messages`](README.md#messages)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/README.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Messages`](README.md#messages)

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`constructor`](../Vonage%20Server%20Client/README.md#constructors)

###### Source

server-client/dist/client.d.ts:30

#### Methods

##### addAuthenticationToRequest()

> **addAuthenticationToRequest**(`request`): `Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

Adds authentication details to the given request based on the configured
authentication type. Handle various ways the Messages API handles auth
The Messages API handles both JWT (preferred) as well as Basic so we
cannot just set a local authType

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The request to which authentication should be added.

###### Returns

`Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

A promise that resolves to the request with added authentication.

###### Overrides

[`Client`](../Vonage%20Server%20Client/README.md#client).[`addAuthenticationToRequest`](../Vonage%20Server%20Client/README.md#addauthenticationtorequest)

###### Source

[messages/lib/messages.ts:55](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/messages.ts#L55)

##### parseResponse()

> `protected` **parseResponse**\<`T`\>(`request`, `response`): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Parses the response based on its content type.

###### Type parameters

• **T**

The expected type of the parsed response data.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The request options.

• **response**: `Response`

The raw response from the request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The parsed response.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`parseResponse`](../Vonage%20Server%20Client/README.md#parseresponse)

###### Source

server-client/dist/client.d.ts:134

##### prepareBody()

> `protected` **prepareBody**(`request`): `undefined` \| `string`

Prepares the body for the request based on the content type.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The request options.

###### Returns

`undefined` \| `string`

- The prepared request body as a string or undefined.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`prepareBody`](../Vonage%20Server%20Client/README.md#preparebody)

###### Source

server-client/dist/client.d.ts:124

##### prepareRequest()

> `protected` **prepareRequest**(`request`): `Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

Prepares the request with necessary headers, authentication, and query parameters.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The initial request options.

###### Returns

`Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

- The modified request options.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`prepareRequest`](../Vonage%20Server%20Client/README.md#preparerequest)

###### Source

server-client/dist/client.d.ts:117

##### send()

> **send**(`message`): `Promise`\<[`MessageSuccess`](README.md#messagesuccess)\>

Sends a message using the Vonage API.

###### Parameters

• **message**: [`AnyChannel`](README.md#anychannel) \| [`SendMessageParams`](README.md#sendmessageparams)

The message to be sent.

###### Returns

`Promise`\<[`MessageSuccess`](README.md#messagesuccess)\>

A promise that resolves to a success response with a message UUID.

###### Source

[messages/lib/messages.ts:80](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/messages.ts#L80)

##### sendDeleteRequest()

> **sendDeleteRequest**\<`T`\>(`url`): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a DELETE request to the specified URL.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the DELETE request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the DELETE request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendDeleteRequest`](../Vonage%20Server%20Client/README.md#senddeleterequest)

###### Source

server-client/dist/client.d.ts:44

##### sendFormSubmitRequest()

> **sendFormSubmitRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a POST request with form data to the specified URL.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**: `Record`\<`string`, `string`\>

Optional payload containing form data to send with the POST request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendFormSubmitRequest`](../Vonage%20Server%20Client/README.md#sendformsubmitrequest)

###### Source

server-client/dist/client.d.ts:52

##### sendGetRequest()

> **sendGetRequest**\<`T`\>(`url`, `queryParams`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a GET request to the specified URL with optional query parameters.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the GET request.

• **queryParams?**

Optional query parameters to append to the URL. These should be compatible with Node's URLSearchParams.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the GET request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendGetRequest`](../Vonage%20Server%20Client/README.md#sendgetrequest)

###### Source

server-client/dist/client.d.ts:60

##### sendPatchRequest()

> **sendPatchRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a PATCH request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the PATCH request.

• **payload?**

Optional payload to be sent as the body of the PATCH request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the PATCH request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendPatchRequest`](../Vonage%20Server%20Client/README.md#sendpatchrequest)

###### Source

server-client/dist/client.d.ts:70

##### sendPostRequest()

> **sendPostRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a POST request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**

Optional payload to be sent as the body of the POST request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendPostRequest`](../Vonage%20Server%20Client/README.md#sendpostrequest)

###### Source

server-client/dist/client.d.ts:80

##### sendPutRequest()

> **sendPutRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a PUT request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the PUT request.

• **payload?**

Optional payload to be sent as the body of the PUT request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the PUT request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendPutRequest`](../Vonage%20Server%20Client/README.md#sendputrequest)

###### Source

server-client/dist/client.d.ts:90

##### sendRequest()

> **sendRequest**\<`T`\>(`request`): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a request adding necessary headers, handling authentication, and parsing the response.

###### Type parameters

• **T**

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The options defining the request, including URL, method, headers, and data.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The parsed response from the request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendRequest`](../Vonage%20Server%20Client/README.md#sendrequest)

###### Source

server-client/dist/client.d.ts:110

##### sendRequestWithData()

> **sendRequestWithData**\<`T`\>(`method`, `url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a request with JSON-encoded data to the specified URL using the provided HTTP method.

###### Type parameters

• **T**

###### Parameters

• **method**: [`POST`](../Vonage%20Vetch/README.md#post) \| [`PUT`](../Vonage%20Vetch/README.md#put) \| [`PATCH`](../Vonage%20Vetch/README.md#patch)

The HTTP method to be used for the request (only POST, PATCH, or PUT are acceptable).

• **url**: `string`

The URL endpoint for the request.

• **payload?**

Optional payload to be sent as the body of the request, JSON-encoded.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendRequestWithData`](../Vonage%20Server%20Client/README.md#sendrequestwithdata)

###### Source

server-client/dist/client.d.ts:101

#### Properties

##### auth

> `protected` **auth**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface)

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`auth`](../Vonage%20Server%20Client/README.md#auth)

###### Source

server-client/dist/client.d.ts:19

##### authType?

> `protected` `optional` **authType**: [`AuthenticationType`](../Vonage%20Server%20Client/README.md#authenticationtype)

The type of authentication used for the client's requests.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`authType`](../Vonage%20Server%20Client/README.md#authtype)

###### Source

server-client/dist/client.d.ts:15

##### config

> `protected` **config**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`config`](../Vonage%20Server%20Client/README.md#config)

###### Source

server-client/dist/client.d.ts:23

##### transformers

> `static` **transformers**: `__module`

Static property containing utility transformers.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`transformers`](../Vonage%20Server%20Client/README.md#transformers)

###### Source

server-client/dist/client.d.ts:11

***

### MessengerAudio

Represents an audio message for the Messenger channel.

#### Extends

- [`AbstractAudioMessage`](README.md#abstractaudiomessage)

#### Implements

- [`MessengerAudioParams`](README.md#messengeraudioparams)

#### Constructors

##### new MessengerAudio()

> **new MessengerAudio**(`params`): [`MessengerAudio`](README.md#messengeraudio)

Sends an audio message to the Facebook Messenger channel.

###### Parameters

• **params**: [`MessengerAudioParams`](README.md#messengeraudioparams)

The parameters for creating a Messenger audio message.

###### Returns

[`MessengerAudio`](README.md#messengeraudio)

###### Overrides

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`constructor`](README.md#constructors-23)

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

###### Source

[messages/lib/classes/Messenger/MessengerAudio.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Messenger/MessengerAudio.ts#L43)

#### Properties

##### audio

> **audio**: [`MessageAudioType`](README.md#messageaudiotype)

###### Implementation of

`MessengerAudioParams.audio`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`audio`](README.md#audio-6)

###### Source

[messages/lib/classes/AbstractAudioMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractAudioMessage.ts#L13)

##### channel

> **channel**: `"messenger"`

The channel for this message (always 'messenger').

###### Source

[messages/lib/classes/Messenger/MessengerAudio.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Messenger/MessengerAudio.ts#L16)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`MessengerAudioParams.clientRef`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`clientRef`](README.md#clientref-22)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`MessengerAudioParams.from`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`from`](README.md#from-45)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"audio"`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`messageType`](README.md#messagetype-22)

###### Source

[messages/lib/classes/AbstractAudioMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractAudioMessage.ts#L12)

##### messenger

> **messenger**: [`MessengerType`](README.md#messengertype)

The messenger information for this message.

###### Implementation of

`MessengerAudioParams.messenger`

###### Source

[messages/lib/classes/Messenger/MessengerAudio.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Messenger/MessengerAudio.ts#L21)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`MessengerAudioParams.to`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`to`](README.md#to-45)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`MessengerAudioParams.webhookUrl`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`webhookUrl`](README.md#webhookurl-22)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`MessengerAudioParams.webhookVersion`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`webhookVersion`](README.md#webhookversion-22)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### MessengerFile

Represents a file message for the Messenger channel.

#### Extends

- [`AbstractFileMessage`](README.md#abstractfilemessage)

#### Implements

- [`MessengerFileParams`](README.md#messengerfileparams)
- [`MessageParams`](README.md#messageparams)

#### Constructors

##### new MessengerFile()

> **new MessengerFile**(`params`): [`MessengerFile`](README.md#messengerfile)

Sends a file message to the Facebook Messenger channel.

###### Parameters

• **params**: [`MessageParams`](README.md#messageparams) & `object` & [`MessengerParams`](README.md#messengerparams)

The parameters for creating a Messenger file message.

###### Returns

[`MessengerFile`](README.md#messengerfile)

###### Overrides

[`AbstractFileMessage`](README.md#abstractfilemessage).[`constructor`](README.md#constructors-24)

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

###### Source

[messages/lib/classes/Messenger/MessengerFile.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Messenger/MessengerFile.ts#L45)

#### Properties

##### channel

> **channel**: `"messenger"`

The channel for this message (always 'messenger').

###### Source

[messages/lib/classes/Messenger/MessengerFile.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Messenger/MessengerFile.ts#L16)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`MessageParams.clientRef`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`clientRef`](README.md#clientref-23)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### file

> **file**: [`MessageFileType`](README.md#messagefiletype)

###### Implementation of

`MessengerFileParams.file`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`file`](README.md#file-6)

###### Source

[messages/lib/classes/AbstractFileMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractFileMessage.ts#L12)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`MessageParams.from`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`from`](README.md#from-46)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"file"`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`messageType`](README.md#messagetype-23)

###### Source

[messages/lib/classes/AbstractFileMessage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractFileMessage.ts#L11)

##### messenger

> **messenger**: [`MessengerType`](README.md#messengertype)

The messenger information for this message.

###### Implementation of

`MessengerFileParams.messenger`

###### Source

[messages/lib/classes/Messenger/MessengerFile.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Messenger/MessengerFile.ts#L21)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`MessageParams.to`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`to`](README.md#to-46)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`MessageParams.webhookUrl`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`webhookUrl`](README.md#webhookurl-23)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`MessageParams.webhookVersion`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`webhookVersion`](README.md#webhookversion-23)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### MessengerImage

Represents an image message for the Messenger channel.

This class extends the `AbstractImageMessage` class and implements the `MessengerImageParams` interface.
It is used for sending image messages on the Messenger channel.

#### Extends

- [`AbstractImageMessage`](README.md#abstractimagemessage)

#### Implements

- [`MessengerImageParams`](README.md#messengerimageparams)

#### Constructors

##### new MessengerImage()

> **new MessengerImage**(`params`): [`MessengerImage`](README.md#messengerimage)

Send an image message using the Facebook Messenger channel.

###### Parameters

• **params**: [`MessengerImageParams`](README.md#messengerimageparams)

The parameters for the image message.

###### Returns

[`MessengerImage`](README.md#messengerimage)

###### Overrides

[`AbstractImageMessage`](README.md#abstractimagemessage).[`constructor`](README.md#constructors-25)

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

###### Source

[messages/lib/classes/Messenger/MessengerImage.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Messenger/MessengerImage.ts#L47)

#### Properties

##### channel

> **channel**: `"messenger"`

The channel for sending the message, which is set to 'messenger'.

###### Source

[messages/lib/classes/Messenger/MessengerImage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Messenger/MessengerImage.ts#L19)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`MessengerImageParams.clientRef`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`clientRef`](README.md#clientref-24)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`MessengerImageParams.from`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`from`](README.md#from-47)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### image

> **image**: [`MessageImageType`](README.md#messageimagetype)

###### Implementation of

`MessengerImageParams.image`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`image`](README.md#image-8)

###### Source

[messages/lib/classes/AbstractImageMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractImageMessage.ts#L13)

##### messageType

> **messageType**: `"image"`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`messageType`](README.md#messagetype-24)

###### Source

[messages/lib/classes/AbstractImageMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractImageMessage.ts#L12)

##### messenger

> **messenger**: [`MessengerType`](README.md#messengertype)

Additional Messenger-specific parameters for the image message.

###### Implementation of

`MessengerImageParams.messenger`

###### Source

[messages/lib/classes/Messenger/MessengerImage.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Messenger/MessengerImage.ts#L24)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`MessengerImageParams.to`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`to`](README.md#to-47)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`MessengerImageParams.webhookUrl`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`webhookUrl`](README.md#webhookurl-24)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`MessengerImageParams.webhookVersion`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`webhookVersion`](README.md#webhookversion-24)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### MessengerText

Represents a text message for the Messenger channel.

#### Extends

- [`AbstractTextMessage`](README.md#abstracttextmessage)

#### Implements

- [`MessengerTextParams`](README.md#messengertextparams)

#### Constructors

##### new MessengerText()

> **new MessengerText**(`params`): [`MessengerText`](README.md#messengertext)

Sends a text message to the Facebook Messenger channel.

###### Parameters

• **params**: [`MessengerTextParams`](README.md#messengertextparams)

The parameters for creating a Messenger text message.

###### Returns

[`MessengerText`](README.md#messengertext)

###### Overrides

[`AbstractTextMessage`](README.md#abstracttextmessage).[`constructor`](README.md#constructors-27)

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

###### Source

[messages/lib/classes/Messenger/MessengerText.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Messenger/MessengerText.ts#L42)

#### Properties

##### channel

> **channel**: `"messenger"`

The channel for this message (always 'messenger').

###### Source

[messages/lib/classes/Messenger/MessengerText.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Messenger/MessengerText.ts#L16)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`MessengerTextParams.clientRef`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`clientRef`](README.md#clientref-26)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`MessengerTextParams.from`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`from`](README.md#from-49)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"text"`

The type of message, which is 'text' for text messages.

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`messageType`](README.md#messagetype-25)

###### Source

[messages/lib/classes/AbstractTextMessage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractTextMessage.ts#L14)

##### messenger

> **messenger**: [`MessengerType`](README.md#messengertype)

The messenger information for this message.

###### Implementation of

`MessengerTextParams.messenger`

###### Source

[messages/lib/classes/Messenger/MessengerText.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Messenger/MessengerText.ts#L21)

##### text

> **text**: `string`

The text content of the message.

###### Implementation of

`MessengerTextParams.text`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`text`](README.md#text-9)

###### Source

[messages/lib/classes/AbstractTextMessage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractTextMessage.ts#L19)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`MessengerTextParams.to`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`to`](README.md#to-49)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`MessengerTextParams.webhookUrl`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`webhookUrl`](README.md#webhookurl-26)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`MessengerTextParams.webhookVersion`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`webhookVersion`](README.md#webhookversion-26)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### MessengerVideo

Represents a video message for the Messenger channel.

#### Extends

- [`AbstractVideoMessage`](README.md#abstractvideomessage)

#### Implements

- [`MessengerVideoParams`](README.md#messengervideoparams)

#### Constructors

##### new MessengerVideo()

> **new MessengerVideo**(`params`): [`MessengerVideo`](README.md#messengervideo)

Send a video message using the Facebook Messenger channel.

###### Parameters

• **params**: [`MessengerVideoParams`](README.md#messengervideoparams)

The parameters for creating a Messenger video message.

###### Returns

[`MessengerVideo`](README.md#messengervideo)

###### Overrides

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`constructor`](README.md#constructors-29)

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

###### Source

[messages/lib/classes/Messenger/MessengerVideo.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Messenger/MessengerVideo.ts#L44)

#### Properties

##### channel

> **channel**: `"messenger"`

The channel for this message (always 'messenger').

###### Source

[messages/lib/classes/Messenger/MessengerVideo.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Messenger/MessengerVideo.ts#L16)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`MessengerVideoParams.clientRef`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`clientRef`](README.md#clientref-28)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`MessengerVideoParams.from`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`from`](README.md#from-51)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"video"`

The type of message, which is 'video' for video messages.

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`messageType`](README.md#messagetype-27)

###### Source

[messages/lib/classes/AbstractVideoMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractVideoMessage.ts#L15)

##### messenger

> **messenger**: [`MessengerType`](README.md#messengertype)

The messenger information for this message.

###### Implementation of

`MessengerVideoParams.messenger`

###### Source

[messages/lib/classes/Messenger/MessengerVideo.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Messenger/MessengerVideo.ts#L21)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`MessengerVideoParams.to`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`to`](README.md#to-51)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### video

> **video**: [`MessageVideoType`](README.md#messagevideotype)

The video content of the message.

###### Implementation of

`MessengerVideoParams.video`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`video`](README.md#video-8)

###### Source

[messages/lib/classes/AbstractVideoMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractVideoMessage.ts#L20)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`MessengerVideoParams.webhookUrl`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`webhookUrl`](README.md#webhookurl-28)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`MessengerVideoParams.webhookVersion`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`webhookVersion`](README.md#webhookversion-28)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### SMS

Send a text message using the SMS channel.

#### Extends

- [`AbstractTextMessage`](README.md#abstracttextmessage)

#### Implements

- [`SMSParams`](README.md#smsparams)

#### Constructors

##### new SMS()

> **new SMS**(`params`, `to`?, `from`?, `clientRef`?): [`SMS`](README.md#sms)

Send an SMS message

###### Parameters

• **params**: `string` \| [`SMSParams`](README.md#smsparams)

The message parameters or text message.

• **to?**: `string`

The recipient's phone number.

• **from?**: `string`

The sender's phone number.

• **clientRef?**: `string`

The client reference for the message.

###### Returns

[`SMS`](README.md#sms)

###### Overrides

[`AbstractTextMessage`](README.md#abstracttextmessage).[`constructor`](README.md#constructors-27)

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

###### Source

[messages/lib/classes/SMS/SMS.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/SMS/SMS.ts#L58)

#### Properties

##### channel

> **channel**: `"sms"`

###### Source

[messages/lib/classes/SMS/SMS.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/SMS/SMS.ts#L13)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`SMSParams.clientRef`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`clientRef`](README.md#clientref-26)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`SMSParams.from`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`from`](README.md#from-49)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"text"`

The type of message, which is 'text' for text messages.

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`messageType`](README.md#messagetype-25)

###### Source

[messages/lib/classes/AbstractTextMessage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractTextMessage.ts#L14)

##### sms?

> `optional` **sms**: [`SMSExtraParams`](README.md#smsextraparams)

###### Implementation of

`SMSParams.sms`

###### Source

[messages/lib/classes/SMS/SMS.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/SMS/SMS.ts#L15)

##### text

> **text**: `string`

The text content of the message.

###### Implementation of

`SMSParams.text`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`text`](README.md#text-9)

###### Source

[messages/lib/classes/AbstractTextMessage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractTextMessage.ts#L19)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`SMSParams.to`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`to`](README.md#to-49)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`SMSParams.webhookUrl`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`webhookUrl`](README.md#webhookurl-26)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`SMSParams.webhookVersion`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`webhookVersion`](README.md#webhookversion-26)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### ViberFile

Represents a file message for the Viber Service channel.

#### Extends

- [`AbstractFileMessage`](README.md#abstractfilemessage)

#### Implements

- [`ViberFileParams`](README.md#viberfileparams)

#### Constructors

##### new ViberFile()

> **new ViberFile**(`params`): [`ViberFile`](README.md#viberfile)

Send a file message using the Viber Service channel.

###### Parameters

• **params**: [`ViberFileParams`](README.md#viberfileparams)

The parameters for the ViberFile message.

###### Returns

[`ViberFile`](README.md#viberfile)

###### Overrides

[`AbstractFileMessage`](README.md#abstractfilemessage).[`constructor`](README.md#constructors-24)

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

###### Source

[messages/lib/classes/Viber/ViberFile.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Viber/ViberFile.ts#L38)

#### Properties

##### channel

> **channel**: `"viber_service"`

###### Source

[messages/lib/classes/Viber/ViberFile.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Viber/ViberFile.ts#L10)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`ViberFileParams.clientRef`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`clientRef`](README.md#clientref-23)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### file

> **file**: [`MessageFileType`](README.md#messagefiletype)

###### Implementation of

`ViberFileParams.file`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`file`](README.md#file-6)

###### Source

[messages/lib/classes/AbstractFileMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractFileMessage.ts#L12)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`ViberFileParams.from`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`from`](README.md#from-46)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"file"`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`messageType`](README.md#messagetype-23)

###### Source

[messages/lib/classes/AbstractFileMessage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractFileMessage.ts#L11)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`ViberFileParams.to`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`to`](README.md#to-46)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`ViberFileParams.webhookUrl`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`webhookUrl`](README.md#webhookurl-23)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`ViberFileParams.webhookVersion`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`webhookVersion`](README.md#webhookversion-23)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### ViberImage

Represents an image message for the Viber Service channel.

#### Extends

- [`AbstractImageMessage`](README.md#abstractimagemessage)

#### Implements

- [`ViberImageParams`](README.md#viberimageparams)

#### Constructors

##### new ViberImage()

> **new ViberImage**(`params`): [`ViberImage`](README.md#viberimage)

Send an image message using the Viber Service channel.

###### Parameters

• **params**: [`ViberImageParams`](README.md#viberimageparams)

The parameters for the ViberImage message.

###### Returns

[`ViberImage`](README.md#viberimage)

###### Overrides

[`AbstractImageMessage`](README.md#abstractimagemessage).[`constructor`](README.md#constructors-25)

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

###### Source

[messages/lib/classes/Viber/ViberImage.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Viber/ViberImage.ts#L43)

#### Properties

##### channel

> **channel**: `"viber_service"`

###### Source

[messages/lib/classes/Viber/ViberImage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Viber/ViberImage.ts#L14)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`ViberImageParams.clientRef`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`clientRef`](README.md#clientref-24)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`ViberImageParams.from`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`from`](README.md#from-47)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### image

> **image**: [`MessageImageType`](README.md#messageimagetype)

###### Implementation of

`ViberImageParams.image`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`image`](README.md#image-8)

###### Source

[messages/lib/classes/AbstractImageMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractImageMessage.ts#L13)

##### messageType

> **messageType**: `"image"`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`messageType`](README.md#messagetype-24)

###### Source

[messages/lib/classes/AbstractImageMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractImageMessage.ts#L12)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`ViberImageParams.to`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`to`](README.md#to-47)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### viberService

> **viberService**: [`ViberActionParams`](README.md#viberactionparams)

###### Implementation of

`ViberImageParams.viberService`

###### Source

[messages/lib/classes/Viber/ViberImage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Viber/ViberImage.ts#L15)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`ViberImageParams.webhookUrl`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`webhookUrl`](README.md#webhookurl-24)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`ViberImageParams.webhookVersion`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`webhookVersion`](README.md#webhookversion-24)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### ViberText

Represents a text message for the Viber Service channel.

#### Extends

- [`AbstractTextMessage`](README.md#abstracttextmessage)

#### Implements

- [`ViberTextParams`](README.md#vibertextparams)

#### Constructors

##### new ViberText()

> **new ViberText**(`params`): [`ViberText`](README.md#vibertext)

Send a text message using the Viber Service channel.

###### Parameters

• **params**: [`ViberTextParams`](README.md#vibertextparams)

The parameters for the ViberText message.

###### Returns

[`ViberText`](README.md#vibertext)

###### Overrides

[`AbstractTextMessage`](README.md#abstracttextmessage).[`constructor`](README.md#constructors-27)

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

###### Source

[messages/lib/classes/Viber/ViberText.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Viber/ViberText.ts#L42)

#### Properties

##### channel

> **channel**: `"viber_service"`

###### Source

[messages/lib/classes/Viber/ViberText.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Viber/ViberText.ts#L14)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`ViberTextParams.clientRef`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`clientRef`](README.md#clientref-26)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`ViberTextParams.from`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`from`](README.md#from-49)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"text"`

The type of message, which is 'text' for text messages.

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`messageType`](README.md#messagetype-25)

###### Source

[messages/lib/classes/AbstractTextMessage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractTextMessage.ts#L14)

##### text

> **text**: `string`

The text content of the message.

###### Implementation of

`ViberTextParams.text`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`text`](README.md#text-9)

###### Source

[messages/lib/classes/AbstractTextMessage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractTextMessage.ts#L19)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`ViberTextParams.to`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`to`](README.md#to-49)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### viberService

> **viberService**: [`ViberActionParams`](README.md#viberactionparams)

###### Implementation of

`ViberTextParams.viberService`

###### Source

[messages/lib/classes/Viber/ViberText.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Viber/ViberText.ts#L15)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`ViberTextParams.webhookUrl`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`webhookUrl`](README.md#webhookurl-26)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`ViberTextParams.webhookVersion`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`webhookVersion`](README.md#webhookversion-26)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### ViberVideo

Represents a video message for the Viber Service channel.

#### Extends

- [`AbstractVideoMessage`](README.md#abstractvideomessage)

#### Implements

- [`ViberVideoParams`](README.md#vibervideoparams)

#### Constructors

##### new ViberVideo()

> **new ViberVideo**(`params`): [`ViberVideo`](README.md#vibervideo)

Send a video message using the Viber Service channel.

###### Parameters

• **params**: [`ViberVideoParams`](README.md#vibervideoparams)

The parameters for the ViberVideo message.

###### Returns

[`ViberVideo`](README.md#vibervideo)

###### Overrides

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`constructor`](README.md#constructors-29)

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

###### Source

[messages/lib/classes/Viber/ViberVideo.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Viber/ViberVideo.ts#L43)

#### Properties

##### channel

> **channel**: `"viber_service"`

###### Source

[messages/lib/classes/Viber/ViberVideo.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Viber/ViberVideo.ts#L13)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`ViberVideoParams.clientRef`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`clientRef`](README.md#clientref-28)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`ViberVideoParams.from`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`from`](README.md#from-51)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"video"`

The type of message, which is 'video' for video messages.

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`messageType`](README.md#messagetype-27)

###### Source

[messages/lib/classes/AbstractVideoMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractVideoMessage.ts#L15)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`ViberVideoParams.to`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`to`](README.md#to-51)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### viberService

> **viberService**: `object` & `object` & [`ViberService`](README.md#viberservice-3)

###### Type declaration

###### duration

> **duration**: `string`

The duration of the video in seconds.

###### fileSize

> **fileSize**: `string`

The file size of the video in MB.

###### Type declaration

###### action

> **action**: [`ViberAction`](README.md#viberaction)

The action associated with the Viber message.

###### Implementation of

`ViberVideoParams.viberService`

###### Source

[messages/lib/classes/Viber/ViberVideo.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/Viber/ViberVideo.ts#L14)

##### video

> **video**: [`MessageVideoType`](README.md#messagevideotype)

The video content of the message.

###### Implementation of

`ViberVideoParams.video`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`video`](README.md#video-8)

###### Source

[messages/lib/classes/AbstractVideoMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractVideoMessage.ts#L20)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`ViberVideoParams.webhookUrl`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`webhookUrl`](README.md#webhookurl-28)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`ViberVideoParams.webhookVersion`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`webhookVersion`](README.md#webhookversion-28)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### WhatsAppAudio

Represents an audio message for WhatsApp.

#### Extends

- [`AbstractAudioMessage`](README.md#abstractaudiomessage)

#### Implements

- [`WhatsAppAudioParams`](README.md#whatsappaudioparams)

#### Constructors

##### new WhatsAppAudio()

> **new WhatsAppAudio**(`params`): [`WhatsAppAudio`](README.md#whatsappaudio)

Sends an audio message to a WhatsApp user.

###### Parameters

• **params**: [`WhatsAppAudioParams`](README.md#whatsappaudioparams)

The parameters for creating a WhatsApp audio message.

###### Returns

[`WhatsAppAudio`](README.md#whatsappaudio)

###### Overrides

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`constructor`](README.md#constructors-23)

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

###### Source

[messages/lib/classes/WhatsApp/WhatsAppAudio.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppAudio.ts#L37)

#### Properties

##### audio

> **audio**: [`MessageAudioType`](README.md#messageaudiotype)

###### Implementation of

`WhatsAppAudioParams.audio`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`audio`](README.md#audio-6)

###### Source

[messages/lib/classes/AbstractAudioMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractAudioMessage.ts#L13)

##### channel

> **channel**: `"whatsapp"`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppAudio.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppAudio.ts#L13)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`WhatsAppAudioParams.clientRef`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`clientRef`](README.md#clientref-22)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### context?

> `optional` **context**: [`WhatsAppContext`](README.md#whatsappcontext)

###### Implementation of

`WhatsAppAudioParams.context`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppAudio.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppAudio.ts#L15)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`WhatsAppAudioParams.from`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`from`](README.md#from-45)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"audio"`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`messageType`](README.md#messagetype-22)

###### Source

[messages/lib/classes/AbstractAudioMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractAudioMessage.ts#L12)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`WhatsAppAudioParams.to`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`to`](README.md#to-45)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`WhatsAppAudioParams.webhookUrl`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`webhookUrl`](README.md#webhookurl-22)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`WhatsAppAudioParams.webhookVersion`

###### Inherited from

[`AbstractAudioMessage`](README.md#abstractaudiomessage).[`webhookVersion`](README.md#webhookversion-22)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### WhatsAppCustom

Represents a custom message for WhatsApp.

#### Extends

- [`AbstractMessage`](README.md#abstractmessage)

#### Implements

- [`WhatsAppCustomParams`](README.md#whatsappcustomparams)

#### Constructors

##### new WhatsAppCustom()

> **new WhatsAppCustom**(`params`): [`WhatsAppCustom`](README.md#whatsappcustom)

Sends a custom message to a WhatsApp user.

###### Parameters

• **params**: [`WhatsAppCustomParams`](README.md#whatsappcustomparams)

The parameters for creating a WhatsApp custom message.

###### Returns

[`WhatsAppCustom`](README.md#whatsappcustom)

###### Overrides

[`AbstractMessage`](README.md#abstractmessage).[`constructor`](README.md#constructors-26)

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

###### Source

[messages/lib/classes/WhatsApp/WhatsAppCustom.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppCustom.ts#L47)

#### Properties

##### channel

> **channel**: `"whatsapp"`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppCustom.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppCustom.ts#L17)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`WhatsAppCustomParams.clientRef`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`clientRef`](README.md#clientref-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### context?

> `optional` **context**: [`WhatsAppContext`](README.md#whatsappcontext)

###### Implementation of

`WhatsAppCustomParams.context`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppCustom.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppCustom.ts#L21)

##### custom

> **custom**: [`WhatsAppCustomType`](README.md#whatsappcustomtype)

###### Implementation of

`WhatsAppCustomParams.custom`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppCustom.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppCustom.ts#L19)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`WhatsAppCustomParams.from`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`from`](README.md#from-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"custom"`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppCustom.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppCustom.ts#L18)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`WhatsAppCustomParams.to`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`to`](README.md#to-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`WhatsAppCustomParams.webhookUrl`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookUrl`](README.md#webhookurl-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`WhatsAppCustomParams.webhookVersion`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookVersion`](README.md#webhookversion-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### WhatsAppFile

Represents a file message for WhatsApp.

#### Extends

- [`AbstractFileMessage`](README.md#abstractfilemessage)

#### Implements

- [`WhatsAppFileParams`](README.md#whatsappfileparams)

#### Constructors

##### new WhatsAppFile()

> **new WhatsAppFile**(`params`): [`WhatsAppFile`](README.md#whatsappfile)

Send a WhatsApp file message.

###### Parameters

• **params**: [`WhatsAppFileParams`](README.md#whatsappfileparams)

The parameters for creating a WhatsApp file message.

###### Returns

[`WhatsAppFile`](README.md#whatsappfile)

###### Overrides

[`AbstractFileMessage`](README.md#abstractfilemessage).[`constructor`](README.md#constructors-24)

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

###### Source

[messages/lib/classes/WhatsApp/WhatsAppFile.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppFile.ts#L38)

#### Properties

##### channel

> **channel**: [`Channels`](README.md#channels) = `Channels.WHATSAPP`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppFile.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppFile.ts#L14)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`WhatsAppFileParams.clientRef`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`clientRef`](README.md#clientref-23)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### context?

> `optional` **context**: [`WhatsAppContext`](README.md#whatsappcontext)

###### Implementation of

`WhatsAppFileParams.context`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppFile.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppFile.ts#L16)

##### file

> **file**: [`MessageFileType`](README.md#messagefiletype)

###### Implementation of

`WhatsAppFileParams.file`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`file`](README.md#file-6)

###### Source

[messages/lib/classes/AbstractFileMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractFileMessage.ts#L12)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`WhatsAppFileParams.from`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`from`](README.md#from-46)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"file"`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`messageType`](README.md#messagetype-23)

###### Source

[messages/lib/classes/AbstractFileMessage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractFileMessage.ts#L11)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`WhatsAppFileParams.to`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`to`](README.md#to-46)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`WhatsAppFileParams.webhookUrl`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`webhookUrl`](README.md#webhookurl-23)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`WhatsAppFileParams.webhookVersion`

###### Inherited from

[`AbstractFileMessage`](README.md#abstractfilemessage).[`webhookVersion`](README.md#webhookversion-23)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### WhatsAppImage

Represents an image message for WhatsApp.

#### Extends

- [`AbstractImageMessage`](README.md#abstractimagemessage)

#### Implements

- [`WhatsAppImageParams`](README.md#whatsappimageparams)

#### Constructors

##### new WhatsAppImage()

> **new WhatsAppImage**(`params`): [`WhatsAppImage`](README.md#whatsappimage)

Sends an image message to a WhatsApp user.

###### Parameters

• **params**: [`WhatsAppImageParams`](README.md#whatsappimageparams)

The parameters for creating a WhatsApp image message.

###### Returns

[`WhatsAppImage`](README.md#whatsappimage)

###### Overrides

[`AbstractImageMessage`](README.md#abstractimagemessage).[`constructor`](README.md#constructors-25)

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

###### Source

[messages/lib/classes/WhatsApp/WhatsAppImage.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppImage.ts#L37)

#### Properties

##### channel

> **channel**: `"whatsapp"`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppImage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppImage.ts#L13)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`WhatsAppImageParams.clientRef`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`clientRef`](README.md#clientref-24)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### context?

> `optional` **context**: [`WhatsAppContext`](README.md#whatsappcontext)

###### Implementation of

`WhatsAppImageParams.context`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppImage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppImage.ts#L15)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`WhatsAppImageParams.from`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`from`](README.md#from-47)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### image

> **image**: [`MessageImageType`](README.md#messageimagetype)

###### Implementation of

`WhatsAppImageParams.image`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`image`](README.md#image-8)

###### Source

[messages/lib/classes/AbstractImageMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractImageMessage.ts#L13)

##### messageType

> **messageType**: `"image"`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`messageType`](README.md#messagetype-24)

###### Source

[messages/lib/classes/AbstractImageMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractImageMessage.ts#L12)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`WhatsAppImageParams.to`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`to`](README.md#to-47)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`WhatsAppImageParams.webhookUrl`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`webhookUrl`](README.md#webhookurl-24)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`WhatsAppImageParams.webhookVersion`

###### Inherited from

[`AbstractImageMessage`](README.md#abstractimagemessage).[`webhookVersion`](README.md#webhookversion-24)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### WhatsAppSticker

Represents a sticker message for WhatsApp.

#### Extends

- [`AbstractMessage`](README.md#abstractmessage)

#### Implements

- [`WhatsAppStickerParams`](README.md#whatsappstickerparams)

#### Constructors

##### new WhatsAppSticker()

> **new WhatsAppSticker**(`params`): [`WhatsAppSticker`](README.md#whatsappsticker)

Send a sticker message to a WhatsApp user.

###### Parameters

• **params**: [`WhatsAppStickerParams`](README.md#whatsappstickerparams)

The parameters for creating a WhatsApp sticker message.

###### Returns

[`WhatsAppSticker`](README.md#whatsappsticker)

###### Overrides

[`AbstractMessage`](README.md#abstractmessage).[`constructor`](README.md#constructors-26)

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

###### Source

[messages/lib/classes/WhatsApp/WhatsAppSticker.ts:62](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppSticker.ts#L62)

#### Properties

##### channel

> **channel**: `"whatsapp"`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppSticker.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppSticker.ts#L18)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`WhatsAppStickerParams.clientRef`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`clientRef`](README.md#clientref-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### context?

> `optional` **context**: [`WhatsAppContext`](README.md#whatsappcontext)

###### Implementation of

`WhatsAppStickerParams.context`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppSticker.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppSticker.ts#L22)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`WhatsAppStickerParams.from`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`from`](README.md#from-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"sticker"`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppSticker.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppSticker.ts#L19)

##### sticker

> **sticker**: [`WhatsAppStickerIdType`](README.md#whatsappstickeridtype) \| [`WhatsAppStickerUrlType`](README.md#whatsappstickerurltype)

###### Implementation of

`WhatsAppStickerParams.sticker`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppSticker.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppSticker.ts#L20)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`WhatsAppStickerParams.to`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`to`](README.md#to-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`WhatsAppStickerParams.webhookUrl`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookUrl`](README.md#webhookurl-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`WhatsAppStickerParams.webhookVersion`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookVersion`](README.md#webhookversion-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### WhatsAppTemplate

Represents a template message for WhatsApp.

#### Extends

- [`AbstractMessage`](README.md#abstractmessage)

#### Implements

- [`WhatsAppTemplateParams`](README.md#whatsapptemplateparams)

#### Constructors

##### new WhatsAppTemplate()

> **new WhatsAppTemplate**(`params`): [`WhatsAppTemplate`](README.md#whatsapptemplate)

Send a template message to a WhatsApp user.

###### Parameters

• **params**: [`WhatsAppTemplateParams`](README.md#whatsapptemplateparams)

The parameters for creating a WhatsApp template message.

###### Returns

[`WhatsAppTemplate`](README.md#whatsapptemplate)

###### Overrides

[`AbstractMessage`](README.md#abstractmessage).[`constructor`](README.md#constructors-26)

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

###### Source

[messages/lib/classes/WhatsApp/WhatsAppTemplate.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppTemplate.ts#L54)

#### Properties

##### channel

> **channel**: `"whatsapp"`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppTemplate.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppTemplate.ts#L18)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`WhatsAppTemplateParams.clientRef`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`clientRef`](README.md#clientref-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### context?

> `optional` **context**: [`WhatsAppContext`](README.md#whatsappcontext)

###### Implementation of

`WhatsAppTemplateParams.context`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppTemplate.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppTemplate.ts#L23)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`WhatsAppTemplateParams.from`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`from`](README.md#from-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"template"`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppTemplate.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppTemplate.ts#L19)

##### template

> **template**: [`WhatsAppTemplateType`](README.md#whatsapptemplatetype)

###### Implementation of

`WhatsAppTemplateParams.template`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppTemplate.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppTemplate.ts#L21)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`WhatsAppTemplateParams.to`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`to`](README.md#to-48)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`WhatsAppTemplateParams.webhookUrl`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookUrl`](README.md#webhookurl-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`WhatsAppTemplateParams.webhookVersion`

###### Inherited from

[`AbstractMessage`](README.md#abstractmessage).[`webhookVersion`](README.md#webhookversion-25)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

##### whatsapp

> **whatsapp**: [`WhatsAppPolicyType`](README.md#whatsapppolicytype)

###### Implementation of

`WhatsAppTemplateParams.whatsapp`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppTemplate.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppTemplate.ts#L20)

***

### WhatsAppText

Represents a text message for WhatsApp.

#### Extends

- [`AbstractTextMessage`](README.md#abstracttextmessage)

#### Implements

- [`WhatsAppTextParams`](README.md#whatsapptextparams)

#### Constructors

##### new WhatsAppText()

> **new WhatsAppText**(`params`): [`WhatsAppText`](README.md#whatsapptext)

Send a WhatsApp text message.

###### Parameters

• **params**: [`WhatsAppTextParams`](README.md#whatsapptextparams)

The parameters for creating a WhatsApp text message.

###### Returns

[`WhatsAppText`](README.md#whatsapptext)

###### Overrides

[`AbstractTextMessage`](README.md#abstracttextmessage).[`constructor`](README.md#constructors-27)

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

###### Source

[messages/lib/classes/WhatsApp/WhatsAppText.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppText.ts#L34)

#### Properties

##### channel

> **channel**: `"whatsapp"`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppText.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppText.ts#L13)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`WhatsAppTextParams.clientRef`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`clientRef`](README.md#clientref-26)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### context?

> `optional` **context**: [`WhatsAppContext`](README.md#whatsappcontext)

###### Implementation of

`WhatsAppTextParams.context`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppText.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppText.ts#L15)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`WhatsAppTextParams.from`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`from`](README.md#from-49)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"text"`

The type of message, which is 'text' for text messages.

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`messageType`](README.md#messagetype-25)

###### Source

[messages/lib/classes/AbstractTextMessage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractTextMessage.ts#L14)

##### text

> **text**: `string`

The text content of the message.

###### Implementation of

`WhatsAppTextParams.text`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`text`](README.md#text-9)

###### Source

[messages/lib/classes/AbstractTextMessage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractTextMessage.ts#L19)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`WhatsAppTextParams.to`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`to`](README.md#to-49)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`WhatsAppTextParams.webhookUrl`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`webhookUrl`](README.md#webhookurl-26)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`WhatsAppTextParams.webhookVersion`

###### Inherited from

[`AbstractTextMessage`](README.md#abstracttextmessage).[`webhookVersion`](README.md#webhookversion-26)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### WhatsAppVideo

Represents a video message for WhatsApp.

#### Extends

- [`AbstractVideoMessage`](README.md#abstractvideomessage)

#### Implements

- [`WhatsAppVideoParams`](README.md#whatsappvideoparams)

#### Constructors

##### new WhatsAppVideo()

> **new WhatsAppVideo**(`params`): [`WhatsAppVideo`](README.md#whatsappvideo)

Sends a video message to a WhatsApp user.

###### Parameters

• **params**: [`WhatsAppVideoParams`](README.md#whatsappvideoparams)

The parameters for creating a WhatsApp video message.

###### Returns

[`WhatsAppVideo`](README.md#whatsappvideo)

###### Overrides

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`constructor`](README.md#constructors-29)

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

###### Source

[messages/lib/classes/WhatsApp/WhatsAppVideo.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppVideo.ts#L38)

#### Properties

##### channel

> **channel**: `"whatsapp"`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppVideo.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppVideo.ts#L13)

##### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

###### Implementation of

`WhatsAppVideoParams.clientRef`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`clientRef`](README.md#clientref-28)

###### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L20)

##### context?

> `optional` **context**: [`WhatsAppContext`](README.md#whatsappcontext)

###### Implementation of

`WhatsAppVideoParams.context`

###### Source

[messages/lib/classes/WhatsApp/WhatsAppVideo.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/WhatsApp/WhatsAppVideo.ts#L15)

##### from

> **from**: `string`

The sender of the message.

###### Implementation of

`WhatsAppVideoParams.from`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`from`](README.md#from-51)

###### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L15)

##### messageType

> **messageType**: `"video"`

The type of message, which is 'video' for video messages.

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`messageType`](README.md#messagetype-27)

###### Source

[messages/lib/classes/AbstractVideoMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractVideoMessage.ts#L15)

##### to

> **to**: `string`

The recipient of the message.

###### Implementation of

`WhatsAppVideoParams.to`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`to`](README.md#to-51)

###### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L10)

##### video

> **video**: [`MessageVideoType`](README.md#messagevideotype)

The video content of the message.

###### Implementation of

`WhatsAppVideoParams.video`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`video`](README.md#video-8)

###### Source

[messages/lib/classes/AbstractVideoMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractVideoMessage.ts#L20)

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

###### Implementation of

`WhatsAppVideoParams.webhookUrl`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`webhookUrl`](README.md#webhookurl-28)

###### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L27)

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

###### Implementation of

`WhatsAppVideoParams.webhookVersion`

###### Inherited from

[`AbstractVideoMessage`](README.md#abstractvideomessage).[`webhookVersion`](README.md#webhookversion-28)

###### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/classes/AbstractMessage.ts#L36)

***

### AnyChannel

> **AnyChannel**: [`AnyMessengerChannel`](README.md#anymessengerchannel) \| [`AnyMMSChannel`](README.md#anymmschannel) \| [`AnyViberChannel`](README.md#anyviberchannel) \| [`AnyWhatsAppChannel`](README.md#anywhatsappchannel) \| [`SMSChannel`](README.md#smschannel)

Represents a union type that can be any of the specific channel message
parameters or configurations, including Messenger, MMS, Viber, WhatsApp, or SMS.

#### Source

[messages/lib/types/Channels/index.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/index.ts#L17)

***

### AnyMMSChannel

> **AnyMMSChannel**: `object` & [`AnyMMSParams`](README.md#anymmsparams)

Represents a union type that includes the 'channel' property set to 'mms'
along with any of the MMS-specific message parameters.

#### Type declaration

##### channel

> **channel**: [`MMS`](README.md#mms)

The channel through which the message will be sent, which is 'mms' for MMS.

#### Source

[messages/lib/types/Channels/MMS/index.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/MMS/index.ts#L30)

***

### AnyMessengerChannel

> **AnyMessengerChannel**: `object` & [`AnyMessengerParams`](README.md#anymessengerparams)

Represents a union type that includes the 'channel' property set to 'messenger'
along with any of the Messenger-specific message parameters or MessengerType.

#### Type declaration

##### channel

> **channel**: [`MESSENGER`](README.md#messenger-11)

The channel through which the message will be sent, which is 'messenger' for Messenger.

#### Source

[messages/lib/types/Channels/Messenger/index.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Messenger/index.ts#L38)

***

### AnyViberChannel

> **AnyViberChannel**: `object` & [`AnyViberParams`](README.md#anyviberparams)

Represents a union type that includes the 'channel' property set to 'viber'
along with any of the Viber-specific message parameters or configurations.

#### Type declaration

##### channel

> **channel**: [`VIBER`](README.md#viber)

The channel through which the message will be sent, which is 'viber' for Viber.

#### Source

[messages/lib/types/Channels/Viber/index.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Viber/index.ts#L39)

***

### AnyWhatsAppChannel

> **AnyWhatsAppChannel**: `object` & [`AnyWhatsAppParams`](README.md#anywhatsappparams)

Represents a union type that includes the 'channel' property set to
'whatsapp_service' along with any of the WhatsApp-specific message parameters or
configurations.

#### Type declaration

##### channel

> **channel**: [`WHATSAPP`](README.md#whatsapp-2)

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

#### Source

[messages/lib/types/Channels/WhatsApp/index.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/WhatsApp/index.ts#L52)

***

### MessageAudioType

> **MessageAudioType**: `object`

Represents an audio message type.

#### Type declaration

##### url

> **url**: `string`

The URL of the audio attachment.

#### Source

[messages/lib/types/MessageAudioType.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/MessageAudioType.ts#L4)

***

### MessageFileType

> **MessageFileType**: `object`

Represents a file message type.

#### Type declaration

##### url

> **url**: `string`

The URL of the file attachment.

#### Source

[messages/lib/types/MessageFileType.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/MessageFileType.ts#L4)

***

### MessageImageType

> **MessageImageType**: `object`

Represents an image message type.

#### Type declaration

##### url

> **url**: `string`

The URL of the image attachment.

#### Source

[messages/lib/types/MessageImageType.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/MessageImageType.ts#L4)

***

### MessageParams

> **MessageParams**: `object`

Represents the parameters for a message.

#### Type declaration

##### clientRef?

> `optional` **clientRef**: `string`

Client reference of up to 100 characters.
The reference will be present in every message status.

##### from

> **from**: `string`

The ID of the message sender.

##### to

> **to**: `string`

The ID of the message recipient.

##### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

##### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

#### Source

[messages/lib/types/MessageParams.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/MessageParams.ts#L4)

***

### MessageParamsAudio

> **MessageParamsAudio**: `object` & [`MessageParams`](README.md#messageparams)

Represents the parameters for a message with audio.

#### Type declaration

##### audio

> **audio**: [`MessageAudioType`](README.md#messageaudiotype)

The audio message content.

#### Source

[messages/lib/types/MessageParamsAudio.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/MessageParamsAudio.ts#L7)

***

### MessageParamsFile

> **MessageParamsFile**: `object` & [`MessageParams`](README.md#messageparams)

Represents the parameters for a message with a file attachment.

#### Type declaration

##### file

> **file**: [`MessageFileType`](README.md#messagefiletype)

The file attachment content.

#### Source

[messages/lib/types/MessageParamsFile.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/MessageParamsFile.ts#L7)

***

### MessageParamsImage

> **MessageParamsImage**: `object` & [`MessageParams`](README.md#messageparams)

Represents the parameters for a message with an image attachment.

#### Type declaration

##### image

> **image**: [`MessageImageType`](README.md#messageimagetype)

The image attachment content.

#### Source

[messages/lib/types/MessageParamsImage.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/MessageParamsImage.ts#L7)

***

### MessageParamsText

> **MessageParamsText**: `object` & [`MessageParams`](README.md#messageparams)

Represents the parameters for a text message.

#### Type declaration

##### text

> **text**: `string`

The text content of the message.

#### Source

[messages/lib/types/MessageParamsText.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/MessageParamsText.ts#L6)

***

### MessageParamsVcard

> **MessageParamsVcard**: [`MessageVcardParams`](README.md#messagevcardparams) & [`MessageParams`](README.md#messageparams)

Represents the parameters for a message containing a vCard.

#### Source

[messages/lib/types/MessageParamsVcard.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/MessageParamsVcard.ts#L7)

***

### MessageParamsVideo

> **MessageParamsVideo**: `object` & [`MessageParams`](README.md#messageparams)

Represents the parameters for a message containing a video.

#### Type declaration

##### video

> **video**: [`MessageVideoType`](README.md#messagevideotype)

The video information to be included in the message.

#### Source

[messages/lib/types/MessageParamsVideo.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/MessageParamsVideo.ts#L7)

***

### MessageSuccess

> **MessageSuccess**: `object`

#### Type declaration

##### messageUUID

> **messageUUID**: `string`

#### Source

[messages/lib/types/MessageSuccess.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/MessageSuccess.ts#L1)

***

### MessageSuccessResponse

> **MessageSuccessResponse**: `object`

Represents a successful response received when sending a message.

This type includes a `message_uuid` field, which is a unique identifier for the sent message.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

#### Type declaration

##### message\_uuid

> **message\_uuid**: `string`

A unique identifier for the sent message.

#### Source

[messages/lib/types/Responses/MessageSuccessResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Responses/MessageSuccessResponse.ts#L12)

***

### MessageVcardParams

> **MessageVcardParams**: `object`

Represents a vCard message type.

#### Type declaration

##### vcard

> **vcard**: [`MessageVcardType`](README.md#messagevcardtype)

#### Source

[messages/lib/types/MessageVcardType.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/MessageVcardType.ts#L16)

***

### MessageVcardType

> **MessageVcardType**: `object`

#### Type declaration

##### caption?

> `optional` **caption**: `string`

Additional text to accompany the vCard.

##### url

> **url**: `string`

The URL of the vCard attachment.

#### Source

[messages/lib/types/MessageVcardType.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/MessageVcardType.ts#L1)

***

### MessageVideoType

> **MessageVideoType**: `object`

Represents a video message type.

#### Type declaration

##### url

> **url**: `string`

The URL of the video attachment.

#### Source

[messages/lib/types/MessageVideoType.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/MessageVideoType.ts#L4)

***

### SMSChannel

> **SMSChannel**: `object` & [`SMSParams`](README.md#smsparams)

Represents an SMS channel message, combining the channel type with SMS-specific parameters.

This type includes the `channel` field specifying the SMS channel and combines
it with the SMS message parameters defined in `SMSParams`.

#### Type declaration

##### channel

> **channel**: [`SMS`](README.md#sms-3)

##### sms?

> `optional` **sms**: [`SMSExtraParams`](README.md#smsextraparams)

##### ttl?

> `optional` **ttl**: `number`

The duration in seconds the delivery of an SMS will be attempted. By
default Vonage attempts delivery for 72 hours, however the maximum
effective value depends on the operator and is typically 24 - 48 hours.
We recommend this value should be kept at its default or at least 30 minutes.

#### Source

[messages/lib/types/Channels/SMSParams.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/SMSParams.ts#L53)

***

### SMSExtraParams

> **SMSExtraParams**: `object`

#### Type declaration

##### contentId?

> `optional` **contentId**: `string`

A string parameter that satisfies regulatory requirements when sending
an SMS to specific countries.

##### encodingType?

> `optional` **encodingType**: `"unicode"` \| `"text"` \| `"auto"`

The encoding type to use for the message. If set to either text or
unicode the specified type will be used. If set to auto (the default),
the Messages API will automatically set the type based on the content
of text; i.e. if unicode characters are detected in text, then the
message will be encoded as unicode, and otherwise as text.

###### Link

https://api.support.vonage.com/hc/en-us/sections/200622473-Country-Specific-Features-and-Restrictions

##### entityId?

> `optional` **entityId**: `string`

A string parameter that satisfies regulatory requirements when sending
an SMS to specific countries.

###### Link

https://api.support.vonage.com/hc/en-us/sections/200622473-Country-Specific-Features-and-Restrictions

#### Source

[messages/lib/types/Channels/SMSParams.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/SMSParams.ts#L18)

***

### SendMessageParams

> **SendMessageParams**: [`AnyMessengerParams`](README.md#anymessengerparams) \| [`AnyViberParams`](README.md#anyviberparams) \| [`AnyWhatsAppParams`](README.md#anywhatsappparams) \| [`AnyMMSParams`](README.md#anymmsparams) \| [`SMSParams`](README.md#smsparams)

Represents parameters for sending various types of messages.
This union type can be used to send messages across different platforms like
Messenger, MMS, SMS, Viber, WhatsApp, etc.
Use the corresponding Type for the specific message type you want to send.

#### Source

[messages/lib/types/SendMessageParams.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/SendMessageParams.ts#L15)

***

### WhatsAppContext

> **WhatsAppContext**: `object`

#### Type declaration

##### messageUUID

> **messageUUID**: `string`

The UUID of the message being replied to/quoted.

#### Source

[messages/lib/types/Channels/WhatsApp/WhatsAppParams.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/WhatsApp/WhatsAppParams.ts#L3)

***

### WhatsAppCustomType

> **WhatsAppCustomType**: `object`

Represents a custom WhatsApp message type with arbitrary properties.

#### Index signature

 \[`key`: `string`\]: `unknown`

#### Source

[messages/lib/types/Channels/WhatsApp/WhatsAppCustomType.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/WhatsApp/WhatsAppCustomType.ts#L6)

***

### WhatsAppFileParams

> **WhatsAppFileParams**: `object` & [`WhatsAppParams`](README.md#whatsappparams)

Represents a WhatsApp file message type.

#### Type declaration

##### file

> **file**: `object` & [`MessageFileType`](README.md#messagefiletype)

The file attachment content.

###### Type declaration

###### caption?

> `optional` **caption**: `string`

An optional caption to accompany the file.

###### name?

> `optional` **name**: `string`

Optional parameter that specifies the name of the file being sent. If not
included, the value for caption will be used as the file name. If neither
name or caption are included, the file name will be parsed from the url.

#### Source

[messages/lib/types/Channels/WhatsApp/WhatsAppFileParams.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/WhatsApp/WhatsAppFileParams.ts#L9)

***

### WhatsAppParams

> **WhatsAppParams**: `object` & [`MessageParams`](README.md#messageparams)

#### Type declaration

##### context?

> `optional` **context**: [`WhatsAppContext`](README.md#whatsappcontext)

An optional context used for quoting/replying to a specific meesage in a
conversation. When used, the WhatsApp UI will display the new message
along with a contextual bubble that displays the quoted/replied to
message's content

#### Source

[messages/lib/types/Channels/WhatsApp/WhatsAppParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/WhatsApp/WhatsAppParams.ts#L10)

***

### WhatsAppPolicyType

> **WhatsAppPolicyType**: `object`

Represents a WhatsApp policy type for deterministic messaging.

#### Type declaration

##### locale

> **locale**: [`WhatsAppLanguageCode`](README.md#whatsapplanguagecode)

The locale for the WhatsApp message, following the WhatsApp language code.

##### policy

> **policy**: `"deterministic"`

The policy type, which is set to 'deterministic'.

#### Source

[messages/lib/types/Channels/WhatsApp/WhatsAppPolicyType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/WhatsApp/WhatsAppPolicyType.ts#L8)

***

### WhatsAppStickerIdType

> **WhatsAppStickerIdType**: `object`

Represents a WhatsApp sticker ID type.

#### Type declaration

##### id

> **id**: `string`

The ID of the WhatsApp sticker.

#### Source

[messages/lib/types/Channels/WhatsApp/WhatsAppStickerIdType.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/WhatsApp/WhatsAppStickerIdType.ts#L6)

***

### WhatsAppStickerUrlType

> **WhatsAppStickerUrlType**: `object`

Represents a WhatsApp sticker by URL.

#### Type declaration

##### url

> **url**: `string`

The URL of the WhatsApp sticker.

#### Source

[messages/lib/types/Channels/WhatsApp/WhatsAppStickerUrlType.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/WhatsApp/WhatsAppStickerUrlType.ts#L6)

***

### WhatsAppTemplateType

> **WhatsAppTemplateType**: `object`

Represents a WhatsApp template for sending structured template messages.

#### Type declaration

##### name

> **name**: `string`

The name of the WhatsApp template.

##### parameters

> **parameters**: `string`[]

An array of parameters for the WhatsApp template.

#### Source

[messages/lib/types/Channels/WhatsApp/WhatsAppTemplateType.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/WhatsApp/WhatsAppTemplateType.ts#L6)

## Parameters

### AnyMMSParams

> **AnyMMSParams**: [`MMSAudioParams`](README.md#mmsaudioparams) \| [`MMSImageParams`](README.md#mmsimageparams) \| [`MMSVcardParams`](README.md#mmsvcardparams) \| [`MMSVideoParams`](README.md#mmsvideoparams)

Represents a union type that can be any of the MMS-specific message parameters.

#### Source

[messages/lib/types/Channels/MMS/index.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/MMS/index.ts#L18)

***

### AnyMessengerParams

> **AnyMessengerParams**: [`MessengerAudioParams`](README.md#messengeraudioparams) \| [`MessengerFileParams`](README.md#messengerfileparams) \| [`MessengerImageParams`](README.md#messengerimageparams) \| [`MessengerParams`](README.md#messengerparams) \| [`MessengerTextParams`](README.md#messengertextparams) \| [`MessengerType`](README.md#messengertype) \| [`MessengerVideoParams`](README.md#messengervideoparams)

Represents a union type that can be any of the Messenger-specific message
parameters or MessengerType.

#### Source

[messages/lib/types/Channels/Messenger/index.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Messenger/index.ts#L25)

***

### AnyViberParams

> **AnyViberParams**: [`ViberAction`](README.md#viberaction) \| [`ViberActionParams`](README.md#viberactionparams) \| [`ViberFileParams`](README.md#viberfileparams) \| [`ViberImageParams`](README.md#viberimageparams) \| [`ViberService`](README.md#viberservice-3) \| [`ViberTextParams`](README.md#vibertextparams) \| [`ViberVideoParams`](README.md#vibervideoparams)

Represents a union type that can be any of the Viber-specific message
parameters or configurations.

#### Source

[messages/lib/types/Channels/Viber/index.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Viber/index.ts#L24)

***

### AnyWhatsAppParams

> **AnyWhatsAppParams**: [`WhatsAppAudioParams`](README.md#whatsappaudioparams) \| [`WhatsAppCustomParams`](README.md#whatsappcustomparams) \| [`WhatsAppFileParams`](README.md#whatsappfileparams) \| [`WhatsAppImageParams`](README.md#whatsappimageparams) \| [`WhatsAppStickerIdType`](README.md#whatsappstickeridtype) \| [`WhatsAppStickerParams`](README.md#whatsappstickerparams) \| [`WhatsAppTemplateParams`](README.md#whatsapptemplateparams) \| [`WhatsAppTextParams`](README.md#whatsapptextparams) \| [`WhatsAppVideoParams`](README.md#whatsappvideoparams)

Represents a union type that can be any of the WhatsApp-specific message
parameters or configurations.

#### Source

[messages/lib/types/Channels/WhatsApp/index.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/WhatsApp/index.ts#L34)

***

### MMSAudioParams

> **MMSAudioParams**: [`MessageParams`](README.md#messageparams) & [`MessageAudioType`](README.md#messageaudiotype)

Represents the parameters for sending an audio message on the MMS channel.

This type combines the common message parameters from `MessageParams` with audio-specific parameters
defined in `MessageAudioType`. It is used when creating an audio message for the MMS channel.

#### Source

[messages/lib/types/Channels/MMS/MMSAudioParams.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/MMS/MMSAudioParams.ts#L13)

***

### MMSImageParams

> **MMSImageParams**: [`MessageParams`](README.md#messageparams) & [`MessageImageType`](README.md#messageimagetype)

Represents the parameters for sending an image message on the MMS channel.

This type combines the common message parameters from `MessageParams` with image-specific parameters
defined in `MessageImageType`. It is used when creating an image message for the MMS channel.

#### Source

[messages/lib/types/Channels/MMS/MMSImageParams.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/MMS/MMSImageParams.ts#L13)

***

### MMSVcardParams

> **MMSVcardParams**: [`MessageParams`](README.md#messageparams) & [`MessageVcardType`](README.md#messagevcardtype)

Represents the parameters for sending a vCard message on the MMS channel.

This type combines the common message parameters from `MessageParams` with vCard-specific parameters
defined in `MessageVcardType`. It is used when creating a vCard message for the MMS channel.

#### Source

[messages/lib/types/Channels/MMS/MMSVcardParams.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/MMS/MMSVcardParams.ts#L13)

***

### MMSVideoParams

> **MMSVideoParams**: [`MessageParams`](README.md#messageparams) & [`MessageVideoType`](README.md#messagevideotype)

Represents the parameters for sending a video message on the MMS channel.

This type combines the common message parameters from `MessageParams` with video-specific parameters
defined in `MessageVideoType`. It is used when creating a video message for the MMS channel.

#### Source

[messages/lib/types/Channels/MMS/MMSVideoParams.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/MMS/MMSVideoParams.ts#L13)

***

### MessengerAudioParams

> **MessengerAudioParams**: [`MessengerParams`](README.md#messengerparams) & [`MessageParamsAudio`](README.md#messageparamsaudio)

Represents parameters for sending an audio message via the Messenger platform.
Combines parameters from both MessengerParams and MessageParamsAudio.

#### Source

[messages/lib/types/Channels/Messenger/MessengerAudioParams.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Messenger/MessengerAudioParams.ts#L11)

***

### MessengerFileParams

> **MessengerFileParams**: `object` & [`MessengerParams`](README.md#messengerparams)

Represents parameters for sending a file message via the Messenger platform.

#### Type declaration

##### file

> **file**: [`MessageFileType`](README.md#messagefiletype)

#### Source

[messages/lib/types/Channels/Messenger/MessengerFileParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Messenger/MessengerFileParams.ts#L10)

***

### MessengerImageParams

> **MessengerImageParams**: [`MessengerParams`](README.md#messengerparams) & [`MessageParamsImage`](README.md#messageparamsimage)

Represents parameters for sending an image message via the Messenger platform.
Combines parameters from both MessengerParams and MessageParamsImage.

#### Source

[messages/lib/types/Channels/Messenger/MessengerImageParams.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Messenger/MessengerImageParams.ts#L11)

***

### MessengerParams

> **MessengerParams**: `object`

Represents parameters specific to the Messenger platform.

#### Type declaration

##### messenger

> **messenger**: [`MessengerType`](README.md#messengertype)

#### Source

[messages/lib/types/Channels/Messenger/MessengerParams.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Messenger/MessengerParams.ts#L9)

***

### MessengerTextParams

> **MessengerTextParams**: [`MessengerParams`](README.md#messengerparams) & [`MessageParamsText`](README.md#messageparamstext)

Represents parameters for sending a text message via the Messenger platform.

#### Source

[messages/lib/types/Channels/Messenger/MessengerTextParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Messenger/MessengerTextParams.ts#L10)

***

### MessengerType

> **MessengerType**: `object`

Represents the type of message to be sent via the Messenger platform.

#### Type declaration

##### category

> **category**: [`MessengerCategory`](README.md#messengercategory)

The category of the Messenger message.

##### tag?

> `optional` **tag**: `string`

An optional tag describing the type and relevance of the 1:1 communication between your app and the end user.

#### Source

[messages/lib/types/Channels/Messenger/MessengerType.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Messenger/MessengerType.ts#L9)

***

### MessengerVideoParams

> **MessengerVideoParams**: [`MessengerParams`](README.md#messengerparams) & [`MessageParamsVideo`](README.md#messageparamsvideo)

Represents parameters for sending a video message via the Messenger platform.

#### Source

[messages/lib/types/Channels/Messenger/MessengerVideoParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Messenger/MessengerVideoParams.ts#L10)

***

### SMSParams

> **SMSParams**: `object` & [`MessageParamsText`](README.md#messageparamstext)

Represents the parameters for sending an SMS message.

This type is an alias for `MessageParamsText` and is used when creating an SMS message.

#### Remarks

The purpose of this type is to ensure a consistent interface for SMS
message parameters, making it easier to extend or modify the type in the
future without impacting existing code that uses it.
It is based on the `MessageParamsText` type.

#### Type declaration

##### sms?

> `optional` **sms**: [`SMSExtraParams`](README.md#smsextraparams)

#### Source

[messages/lib/types/Channels/SMSParams.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/SMSParams.ts#L16)

***

### ViberAction

> **ViberAction**: `object`

Represents an action associated with a Viber message.

#### Type declaration

##### text

> **text**: `string`

The text displayed for the action.

##### url

> **url**: `string`

The URL to be opened when the action is triggered.

#### Source

[messages/lib/types/Channels/Viber/ViberAction.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Viber/ViberAction.ts#L7)

***

### ViberActionParams

> **ViberActionParams**: `object` & [`ViberService`](README.md#viberservice-3)

Represents parameters for a Viber action message.

#### Type declaration

##### action

> **action**: [`ViberAction`](README.md#viberaction)

The action associated with the Viber message.

#### Source

[messages/lib/types/Channels/Viber/ViberActionParams.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Viber/ViberActionParams.ts#L9)

***

### ViberFileParams

> **ViberFileParams**: `object` & [`MessageParams`](README.md#messageparams)

Represents parameters for sending a file via Viber.

#### Type declaration

##### file

> **file**: `object` & [`MessageFileType`](README.md#messagefiletype)

###### Type declaration

###### name?

> `optional` **name**: `string`

The name and extension of the file.

#### Source

[messages/lib/types/Channels/Viber/ViberFileParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Viber/ViberFileParams.ts#L10)

***

### ViberImageParams

> **ViberImageParams**: `object` & [`MessageParamsImage`](README.md#messageparamsimage)

Represents parameters for sending an image via Viber.

#### Type declaration

##### viberService

> **viberService**: [`ViberActionParams`](README.md#viberactionparams)

The Viber action parameters for sending the image.

#### Source

[messages/lib/types/Channels/Viber/ViberImageParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Viber/ViberImageParams.ts#L10)

***

### ViberService

> **ViberService**: `object`

Represents parameters for a Viber service message.

#### Type declaration

##### category

> **category**: [`ViberCategory`](README.md#vibercategory)

The category of the Viber service message.

##### ttl

> **ttl**: `number`

The time-to-live (TTL) of the message to be delivered in seconds.
If the message is not delivered within this time, it will be deleted.

##### type

> **type**: `string`

The Viber-specific type definition.
To use "template," please contact your Vonage Account Manager to set up templates.
To find out more, please visit the product page.

#### Source

[messages/lib/types/Channels/Viber/ViberService.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Viber/ViberService.ts#L9)

***

### ViberTextParams

> **ViberTextParams**: `object` & [`MessageParamsText`](README.md#messageparamstext)

Represents parameters for sending a text message via Viber with action buttons.

#### Type declaration

##### text

> **text**: `string`

The text content of the message.

##### viberService

> **viberService**: [`ViberActionParams`](README.md#viberactionparams)

The Viber service and action parameters for the message.

#### Source

[messages/lib/types/Channels/Viber/ViberTextParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Viber/ViberTextParams.ts#L10)

***

### ViberVideoParams

> **ViberVideoParams**: `object` & [`MessageParamsVideo`](README.md#messageparamsvideo)

Represents parameters for sending a video message via Viber with action buttons.

#### Type declaration

##### viberService

> **viberService**: `object` & [`ViberActionParams`](README.md#viberactionparams)

The Viber service, action parameters, and video message details.

###### Type declaration

###### duration

> **duration**: `string`

The duration of the video in seconds.

###### fileSize

> **fileSize**: `string`

The file size of the video in MB.

##### video

> **video**: `object`

The details of the video message to be sent.

##### video.caption?

> `optional` **caption**: `string`

The caption to be displayed with the video.

##### video.thumbUrl?

> `optional` **thumbUrl**: `string`

The URL of the thumbnail image to be displayed with the video.

##### video.url

> **url**: `string`

The URL of the video attachment.

#### Source

[messages/lib/types/Channels/Viber/ViberVideoParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/Viber/ViberVideoParams.ts#L10)

***

### WhatsAppAudioParams

> **WhatsAppAudioParams**: [`WhatsAppParams`](README.md#whatsappparams) & [`MessageParamsAudio`](README.md#messageparamsaudio)

Represents parameters for sending an audio message via WhatsApp.

#### Source

[messages/lib/types/Channels/WhatsApp/WhatsAppAudioParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/WhatsApp/WhatsAppAudioParams.ts#L10)

***

### WhatsAppCustomParams

> **WhatsAppCustomParams**: `object` & [`WhatsAppParams`](README.md#whatsappparams)

Represents parameters for sending a custom WhatsApp message with a file attachment.

#### Type declaration

##### custom

> **custom**: [`WhatsAppCustomType`](README.md#whatsappcustomtype)

The custom WhatsApp message type.

#### Source

[messages/lib/types/Channels/WhatsApp/WhatsAppCustomParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/WhatsApp/WhatsAppCustomParams.ts#L10)

***

### WhatsAppImageParams

> **WhatsAppImageParams**: [`WhatsAppParams`](README.md#whatsappparams) & [`MessageParamsImage`](README.md#messageparamsimage)

Represents a WhatsApp image message type.

#### Source

[messages/lib/types/Channels/WhatsApp/WhatsAppImageParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/WhatsApp/WhatsAppImageParams.ts#L10)

***

### WhatsAppStickerParams

> **WhatsAppStickerParams**: `object` & [`WhatsAppParams`](README.md#whatsappparams)

Represents WhatsApp sticker parameters for sending stickers in a message.

#### Type declaration

##### sticker

> **sticker**: [`WhatsAppStickerIdType`](README.md#whatsappstickeridtype) \| [`WhatsAppStickerUrlType`](README.md#whatsappstickerurltype)

The sticker to be sent, which can be either a sticker ID or a sticker URL.

#### Source

[messages/lib/types/Channels/WhatsApp/WhatsAppStickerParams.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/WhatsApp/WhatsAppStickerParams.ts#L11)

***

### WhatsAppTemplateParams

> **WhatsAppTemplateParams**: `object` & [`WhatsAppParams`](README.md#whatsappparams)

Represents WhatsApp template message parameters.

#### Type declaration

##### template

> **template**: [`WhatsAppTemplateType`](README.md#whatsapptemplatetype)

The WhatsApp template to be sent.

##### whatsapp

> **whatsapp**: [`WhatsAppPolicyType`](README.md#whatsapppolicytype)

WhatsApp policy type for the template message.

#### Source

[messages/lib/types/Channels/WhatsApp/WhatsAppTemplateParams.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/WhatsApp/WhatsAppTemplateParams.ts#L11)

***

### WhatsAppTextParams

> **WhatsAppTextParams**: [`WhatsAppParams`](README.md#whatsappparams) & [`MessageParamsText`](README.md#messageparamstext)

Represents a text message type for WhatsApp.

#### Source

[messages/lib/types/Channels/WhatsApp/WhatsAppTextParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/WhatsApp/WhatsAppTextParams.ts#L10)

***

### WhatsAppVideoParams

> **WhatsAppVideoParams**: [`WhatsAppParams`](README.md#whatsappparams) & [`MessageParamsVideo`](README.md#messageparamsvideo)

Represents a video message type for WhatsApp.

#### Source

[messages/lib/types/Channels/WhatsApp/WhatsAppVideoParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Channels/WhatsApp/WhatsAppVideoParams.ts#L10)

## Requests

### MMSAudioRequest

> **MMSAudioRequest**: `object`

Represents a request for sending an audio message via the MMS (Multimedia Messaging Service) channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### audio

> **audio**: `object`

The audio content of the message, including the URL of the audio and an optional caption.

##### audio.caption?

> `optional` **caption**: `string`

An optional caption or description for the audio message.

##### audio.url

> **url**: `string`

The URL of the audio file to be sent in the message.

##### channel

> **channel**: `"mms"`

The channel through which the message will be sent, which is 'mms' for MMS.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### from

> **from**: `string`

The sender's phone number or identifier.

##### message\_type

> **message\_type**: `"audio"`

The type of the message, which is 'audio' for an audio message.

##### to

> **to**: `string`

The recipient's phone number or identifier.

#### Source

[messages/lib/types/Requests/MMSAudioRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/MMSAudioRequest.ts#L11)

***

### MMSImageRequest

> **MMSImageRequest**: `object`

Represents a request for sending an image message via the MMS (Multimedia Messaging Service) channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"mms"`

The channel through which the message will be sent, which is 'mms' for MMS.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### from

> **from**: `string`

The sender's phone number or identifier.

##### image

> **image**: `object`

The image content of the message, including the URL of the image and an optional caption.

##### image.caption?

> `optional` **caption**: `string`

An optional caption or description for the image message.

##### image.url

> **url**: `string`

The URL of the image file to be sent in the message.

##### message\_type

> **message\_type**: `"image"`

The type of the message, which is 'image' for an image message.

##### to

> **to**: `string`

The recipient's phone number or identifier.

#### Source

[messages/lib/types/Requests/MMSImageRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/MMSImageRequest.ts#L11)

***

### MMSVcardRequest

> **MMSVcardRequest**: `object`

Represents a request for sending a vCard message via the MMS (Multimedia Messaging Service) channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"mms"`

The channel through which the message will be sent, which is 'mms' for MMS.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### from

> **from**: `string`

The sender's phone number or identifier.

##### message\_type

> **message\_type**: `"vcard"`

The type of the message, which is 'vcard' for a vCard message.

##### to

> **to**: `string`

The recipient's phone number or identifier.

##### vcard

> **vcard**: `object`

The vCard content of the message, including the URL of the vCard file.

##### vcard.url

> **url**: `string`

The URL of the vCard file to be sent in the message.

#### Source

[messages/lib/types/Requests/MMSVcardRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/MMSVcardRequest.ts#L11)

***

### MMSVideoRequest

> **MMSVideoRequest**: `object`

Represents a request for sending a video message via the MMS (Multimedia Messaging Service) channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"mms"`

The channel through which the message will be sent, which is 'mms' for MMS.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### from

> **from**: `string`

The sender's phone number or identifier.

##### message\_type

> **message\_type**: `"video"`

The type of the message, which is 'video' for a video message.

##### to

> **to**: `string`

The recipient's phone number or identifier.

##### video

> **video**: `object`

The video content of the message, including the URL of the video file and an optional caption.

##### video.caption?

> `optional` **caption**: `string`

An optional caption for the video.

##### video.url

> **url**: `string`

The URL of the video file to be sent in the message.

#### Source

[messages/lib/types/Requests/MMSVideoRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/MMSVideoRequest.ts#L11)

***

### MessengerAudioRequest

> **MessengerAudioRequest**: `object`

Represents a request to send an audio message via the Messenger channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure request structure before it's transformed into `snake_case` for the API call.

#### Type declaration

##### audio

> **audio**: `object`

The audio content of the message, including the URL of the audio file.

##### audio.url

> **url**: `string`

The URL of the audio file.

##### channel

> **channel**: `"messenger"`

The channel for sending the message, which is set to 'messenger'.

##### client\_ref

> **client\_ref**: `string`

A client reference string for tracking the message.

##### from

> **from**: `string`

The sender of the message.

##### message\_type

> **message\_type**: `"audio"`

The message type, which is set to 'audio' for an audio message.

##### messenger

> **messenger**: [`MessengerType`](README.md#messengertype)

Additional details about the Messenger message type.

##### to

> **to**: `string`

The recipient of the message.

#### Source

[messages/lib/types/Requests/MessengerAudioRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/MessengerAudioRequest.ts#L13)

***

### MessengerFileRequest

> **MessengerFileRequest**: `object`

Represents a request to send a file message via the Messenger channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure request structure before it's transformed into `snake_case` for the API call.

#### Type declaration

##### channel

> **channel**: `"messenger"`

The channel for sending the message, which is set to 'messenger'.

##### client\_ref

> **client\_ref**: `string`

A client reference string for tracking the message.

##### file

> **file**: `object`

The file content of the message, including the URL of the file.

##### file.url

> **url**: `string`

The URL of the file.

##### from

> **from**: `string`

The sender of the message.

##### message\_type

> **message\_type**: `"file"`

The message type, which is set to 'file' for a file message.

##### messenger

> **messenger**: [`MessengerType`](README.md#messengertype)

Additional details about the Messenger message type.

##### to

> **to**: `string`

The recipient of the message.

#### Source

[messages/lib/types/Requests/MessengerFileRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/MessengerFileRequest.ts#L13)

***

### MessengerImageRequest

> **MessengerImageRequest**: `object`

Represents a request to send an image message via the Messenger channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure request structure before it's transformed into `snake_case` for the API call.

#### Type declaration

##### channel

> **channel**: `"messenger"`

The channel for sending the message, which is set to 'messenger'.

##### client\_ref

> **client\_ref**: `string`

A client reference string for tracking the message.

##### from

> **from**: `string`

The sender of the message.

##### image

> **image**: `object`

The image content of the message, including the URL of the image.

##### image.url

> **url**: `string`

The URL of the image.

##### message\_type

> **message\_type**: `"image"`

The message type, which is set to 'image' for an image message.

##### messenger

> **messenger**: [`MessengerType`](README.md#messengertype)

Additional details about the Messenger message type.

##### to

> **to**: `string`

The recipient of the message.

#### Source

[messages/lib/types/Requests/MessengerImageRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/MessengerImageRequest.ts#L13)

***

### MessengerTextRequest

> **MessengerTextRequest**: `object`

Represents a request for sending a text message via the Messenger channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"messenger"`

The channel through which the message will be sent, which is 'messenger' for Messenger.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### from

> **from**: `string`

The sender's phone number or identifier.

##### message\_type

> **message\_type**: `"text"`

The type of the message, which is 'text' for a text message.

##### messenger

> **messenger**: [`MessengerType`](README.md#messengertype)

Additional information specific to the Messenger channel.

##### text

> **text**: `string`

The text content of the message.

##### to

> **to**: `string`

The recipient's phone number or identifier.

#### Source

[messages/lib/types/Requests/MessengerTextRequest.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/MessengerTextRequest.ts#L12)

***

### MessengerVideoRequest

> **MessengerVideoRequest**: `object`

Represents a request for sending a video message via the Messenger channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"messenger"`

The channel through which the message will be sent, which is 'messenger' for Messenger.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### from

> **from**: `string`

The sender's phone number or identifier.

##### message\_type

> **message\_type**: `"video"`

The type of the message, which is 'video' for a video message.

##### messenger

> **messenger**: [`MessengerType`](README.md#messengertype)

Additional information specific to the Messenger channel.

##### to

> **to**: `string`

The recipient's phone number or identifier.

##### video

> **video**: `object`

The video content of the message.

##### video.url

> **url**: `string`

The URL of the video to be sent in the message.

#### Source

[messages/lib/types/Requests/MessengerVideoRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/MessengerVideoRequest.ts#L13)

***

### SMSMessageRequest

> **SMSMessageRequest**: `object`

Represents a request for sending a text message via the SMS (Short Message Service) channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"sms"`

The channel through which the message will be sent, which is 'sms' for SMS.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### from

> **from**: `string`

The sender's phone number or identifier.

##### message\_type

> **message\_type**: `"text"`

The type of the message, which is 'text' for a text message.

##### sms?

> `optional` **sms**: `object`

##### sms.content\_id?

> `optional` **content\_id**: `string`

A string parameter that satisfies regulatory requirements when sending
an SMS to specific countries.

##### sms.encoding\_type?

> `optional` **encoding\_type**: `"unicode"` \| `"text"` \| `"auto"`

The encoding type to use for the message. If set to either text or
unicode the specified type will be used. If set to auto (the default),
the Messages API will automatically set the type based on the content
of text; i.e. if unicode characters are detected in text, then the
message will be encoded as unicode, and otherwise as text.

###### Link

https://api.support.vonage.com/hc/en-us/sections/200622473-Country-Specific-Features-and-Restrictions

##### sms.entity\_id?

> `optional` **entity\_id**: `string`

A string parameter that satisfies regulatory requirements when sending
an SMS to specific countries.

###### Link

https://api.support.vonage.com/hc/en-us/sections/200622473-Country-Specific-Features-and-Restrictions

##### text

> **text**: `string`

The text content of the message.

##### to

> **to**: `string`

The recipient's phone number.

#### Source

[messages/lib/types/Requests/SMSMessageRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/SMSMessageRequest.ts#L11)

***

### ViberFileRequest

> **ViberFileRequest**: `object`

Represents a request for sending a file message via the Viber Service channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"viber_service"`

The channel through which the message will be sent, which is 'viber_service' for Viber Service.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### file

> **file**: `object`

The file content to be sent, including the URL and name.

##### file.name

> **name**: `string`

The name of the file.

##### file.url

> **url**: `string`

The URL of the file to be sent.

##### from

> **from**: `string`

The sender's identifier.

##### message\_type

> **message\_type**: `"file"`

The type of the message, which is 'file' for a file message.

##### to

> **to**: `string`

The recipient's identifier.

##### viber\_service

> **viber\_service**: [`ViberService`](README.md#viberservice-3)

The Viber service configuration.

#### Source

[messages/lib/types/Requests/ViberFileRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/ViberFileRequest.ts#L13)

***

### ViberImageRequest

> **ViberImageRequest**: `object`

Represents a request for sending an image message via the Viber Service channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"viber_service"`

The channel through which the message will be sent, which is 'viber_service' for Viber Service.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### from

> **from**: `string`

The sender's identifier.

##### image

> **image**: `object`

The image content to be sent, including the URL and optional caption.

##### image.caption?

> `optional` **caption**: `string`

An optional caption for the image.

##### image.url

> **url**: `string`

The URL of the image to be sent.

##### message\_type

> **message\_type**: `"image"`

The type of the message, which is 'image' for an image message.

##### to

> **to**: `string`

The recipient's identifier.

##### viber\_service

> **viber\_service**: [`ViberService`](README.md#viberservice-3)

The Viber service configuration.

#### Source

[messages/lib/types/Requests/ViberImageRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/ViberImageRequest.ts#L13)

***

### ViberTextRequest

> **ViberTextRequest**: `object`

Represents a request for sending a text message via the Viber Service channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"viber_service"`

The channel through which the message will be sent, which is 'viber_service' for Viber Service.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### from

> **from**: `string`

The sender's identifier.

##### message\_type

> **message\_type**: `"text"`

The type of the message, which is 'text' for a text message.

##### text

> **text**: `string`

The text content of the message.

##### to

> **to**: `string`

The recipient's identifier.

##### viber\_service

> **viber\_service**: [`ViberService`](README.md#viberservice-3)

The Viber service configuration.

#### Source

[messages/lib/types/Requests/ViberTextRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/ViberTextRequest.ts#L13)

***

### ViberVideoRequest

> **ViberVideoRequest**: `object`

Represents a request for sending a video message via the Viber Service channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"viber_service"`

The channel through which the message will be sent, which is 'viber_service' for Viber Service.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### from

> **from**: `string`

The sender's identifier.

##### message\_type

> **message\_type**: `"video"`

The type of the message, which is 'video' for a video message.

##### to

> **to**: `string`

The recipient's identifier.

##### viber\_service

> **viber\_service**: [`ViberService`](README.md#viberservice-3)

The Viber service configuration.

##### video

> **video**: `object`

The video content of the message, including its URL and optional caption and thumbnail URL.

##### video.caption?

> `optional` **caption**: `string`

An optional caption for the video.

##### video.thumb\_url?

> `optional` **thumb\_url**: `string`

An optional URL for the video's thumbnail.

##### video.url

> **url**: `string`

The URL of the video.

#### Source

[messages/lib/types/Requests/ViberVideoRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/ViberVideoRequest.ts#L13)

***

### WhatsAppAudioRequest

> **WhatsAppAudioRequest**: `object`

Represents a request for sending an audio message via the WhatsApp channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### audio

> **audio**: `object`

The audio content of the message, including its URL.

##### audio.url

> **url**: `string`

The URL of the audio.

##### channel

> **channel**: `"whatsapp"`

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### from

> **from**: `string`

The sender's identifier.

##### message\_type

> **message\_type**: `"audio"`

The type of the message, which is 'audio' for an audio message.

##### to

> **to**: `string`

The recipient's identifier.

#### Source

[messages/lib/types/Requests/WhatsAppAudioRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/WhatsAppAudioRequest.ts#L11)

***

### WhatsAppCustomRequest

> **WhatsAppCustomRequest**: `object`

Represents a request for sending a custom message via the WhatsApp channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"whatsapp"`

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### custom

> **custom**: `Record`\<`string`, `unknown`\>

The custom content of the message as a record of unknown type.

##### from

> **from**: `string`

The sender's identifier.

##### message\_type

> **message\_type**: `"custom"`

The type of the message, which is 'custom' for a custom message.

##### to

> **to**: `string`

The recipient's identifier.

#### Source

[messages/lib/types/Requests/WhatsAppCustomRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/WhatsAppCustomRequest.ts#L11)

***

### WhatsAppFileRequest

> **WhatsAppFileRequest**: `object`

Represents a request for sending a file message via the WhatsApp channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"whatsapp"`

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### file

> **file**: `object`

The file content of the message, including the URL of the file and an optional caption.

##### file.caption?

> `optional` **caption**: `string`

An optional caption for the file.

##### file.url

> **url**: `string`

The URL of the file to be sent.

##### from

> **from**: `string`

The sender's identifier.

##### message\_type

> **message\_type**: `"file"`

The type of the message, which is 'file' for a file message.

##### to

> **to**: `string`

The recipient's identifier.

#### Source

[messages/lib/types/Requests/WhatsAppFileRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/WhatsAppFileRequest.ts#L11)

***

### WhatsAppImageRequest

> **WhatsAppImageRequest**: `object`

Represents a request for sending an image message via the WhatsApp channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"whatsapp"`

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### from

> **from**: `string`

The sender's identifier.

##### image

> **image**: `object`

The image content of the message, including the URL of the image and an optional caption.

##### image.caption?

> `optional` **caption**: `string`

An optional caption for the image.

##### image.url

> **url**: `string`

The URL of the image to be sent.

##### message\_type

> **message\_type**: `"image"`

The type of the message, which is 'image' for an image message.

##### to

> **to**: `string`

The recipient's identifier.

#### Source

[messages/lib/types/Requests/WhatsAppImageRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/WhatsAppImageRequest.ts#L11)

***

### WhatsAppStickerIdRequest

> **WhatsAppStickerIdRequest**: `object`

Represents a request for sending a sticker message via the WhatsApp channel using a sticker ID.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"whatsapp"`

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### from

> **from**: `string`

The sender's identifier.

##### message\_type

> **message\_type**: `"sticker"`

The type of the message, which is 'sticker' for a sticker message.

##### sticker

> **sticker**: `object`

The sticker content of the message, including the sticker ID.

##### sticker.id

> **id**: `string`

The ID of the sticker to be sent.

##### to

> **to**: `string`

The recipient's identifier.

#### Source

[messages/lib/types/Requests/WhatsAppStickerIdRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/WhatsAppStickerIdRequest.ts#L11)

***

### WhatsAppStickerUrlRequest

> **WhatsAppStickerUrlRequest**: `object`

Represents a request for sending a sticker message via the WhatsApp channel using a sticker URL.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"whatsapp"`

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### from

> **from**: `string`

The sender's identifier.

##### message\_type

> **message\_type**: `"sticker"`

The type of the message, which is 'sticker' for a sticker message.

##### sticker

> **sticker**: `object`

The sticker content of the message, including the sticker URL.

##### sticker.url

> **url**: `string`

The URL of the sticker to be sent.

##### to

> **to**: `string`

The recipient's identifier.

#### Source

[messages/lib/types/Requests/WhatsAppStickerUrlRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/WhatsAppStickerUrlRequest.ts#L11)

***

### WhatsAppTemplateRequest

> **WhatsAppTemplateRequest**: `object`

Represents a request for sending a template message via the WhatsApp channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"whatsapp"`

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### from

> **from**: `string`

The sender's identifier.

##### message\_type

> **message\_type**: `"template"`

The type of the message, which is 'template' for a template message.

##### template

> **template**: [`WhatsAppTemplateType`](README.md#whatsapptemplatetype)

The template content of the message, including the template type.

##### to

> **to**: `string`

The recipient's identifier.

##### whatsapp

> **whatsapp**: [`WhatsAppPolicyType`](README.md#whatsapppolicytype)

The policy and locale settings for sending the WhatsApp template message.

#### Source

[messages/lib/types/Requests/WhatsAppTemplateRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/WhatsAppTemplateRequest.ts#L13)

***

### WhatsAppTextRequest

> **WhatsAppTextRequest**: `object`

Represents a request for sending a text message via the WhatsApp channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"whatsapp"`

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### from

> **from**: `string`

The sender's identifier.

##### message\_type

> **message\_type**: `"text"`

The type of the message, which is 'text' for a text message.

##### text

> **text**: `string`

The text content of the message.

##### to

> **to**: `string`

The recipient's identifier.

#### Source

[messages/lib/types/Requests/WhatsAppTextRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/WhatsAppTextRequest.ts#L11)

***

### WhatsAppVideoRequest

> **WhatsAppVideoRequest**: `object`

Represents a request for sending a video message via the WhatsApp channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channel

> **channel**: `"whatsapp"`

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

##### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

##### from

> **from**: `string`

The sender's identifier.

##### message\_type

> **message\_type**: `"video"`

The type of the message, which is 'video' for a video message.

##### to

> **to**: `string`

The recipient's identifier.

##### video

> **video**: `object`

The video content of the message, including the URL and an optional caption.

##### video.caption?

> `optional` **caption**: `string`

An optional caption for the video.

##### video.url

> **url**: `string`

The URL of the video.

#### Source

[messages/lib/types/Requests/WhatsAppVideoRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/messages/lib/types/Requests/WhatsAppVideoRequest.ts#L11)
