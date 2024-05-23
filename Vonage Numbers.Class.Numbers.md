[**Vonage Numbers**](Vonage%20Numbers/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Numbers](Vonage%20Numbers/README.md) / Numbers

# Class: Numbers

Client for buying, canceling, and searching for phone numbers.

## Examples

Create a standalone Numbers client

```ts
import { Numbers } from '@vonage/numbers';

const numbersClient = new Numbers({
 apiKey: VONAGE_API_KEY,
 apiSecret: VONAGE_API_SECRET
});
```

Create an Numbers client from the Vonage client

```ts
import { Vonage } from '@vonage/server-client';

const vonage = new Vonage({
  apiKey: VONAGE_API_KEY,
  apiSecret: VONAGE_API_SECRET
});

const numbersClient = vonage.numbers;
```

## Extends

- [`Client`](Vonage%20Server%20Client.Class.Client.md)

## Constructors

### new Numbers()

> **new Numbers**(`credentials`, `options`?): [`Numbers`](Vonage%20Numbers.Class.Numbers.md)

Creates a new instance of the Client.

#### Parameters

• **credentials**: [`AuthParams`](Vonage%20Auth.Type.AuthParams.md) \| [`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](Vonage%20Server%20Client.Type.ConfigParams.md)

Optional configuration settings for the client.

#### Returns

[`Numbers`](Vonage%20Numbers.Class.Numbers.md)

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`constructor`](Vonage%20Server%20Client.Class.Client.md#constructors)

#### Source

server-client/dist/client.d.ts:30

## Properties

### auth

> `protected` **auth**: [`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md)

The authentication instance responsible for generating authentication headers and query parameters.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`auth`](Vonage%20Server%20Client.Class.Client.md#auth)

#### Source

server-client/dist/client.d.ts:19

***

### authType

> `protected` **authType**: [`AuthenticationType`](Vonage%20Server%20Client.Enumeration.AuthenticationType.md) = `AuthenticationType.QUERY_KEY_SECRET`

The type of authentication used for the client's requests.

#### Overrides

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`authType`](Vonage%20Server%20Client.Class.Client.md#authtype)

#### Source

[numbers/lib/numbers.ts:124](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/numbers/lib/numbers.ts#L124)

***

### config

> `protected` **config**: [`ConfigParams`](Vonage%20Server%20Client.Type.ConfigParams.md)

Configuration settings for the client, including default hosts for various services and other request settings.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`config`](Vonage%20Server%20Client.Class.Client.md#config)

#### Source

server-client/dist/client.d.ts:23

***

### transformers

> `static` **transformers**: `__module`

Static property containing utility transformers.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`transformers`](Vonage%20Server%20Client.Class.Client.md#transformers)

#### Source

server-client/dist/client.d.ts:11

## Methods

### addAuthenticationToRequest()

> **addAuthenticationToRequest**(`request`): `Promise`\<[`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)\>

Adds the appropriate authentication headers or parameters to the request based on the authentication type.

#### Parameters

• **request**: [`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)

The request options to which authentication needs to be added.

#### Returns

`Promise`\<[`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)\>

- The request options with the added authentication.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`addAuthenticationToRequest`](Vonage%20Server%20Client.Class.Client.md#addauthenticationtorequest)

#### Source

server-client/dist/client.d.ts:37

***

### buyNumber()

> **buyNumber**(`params`): `Promise`\<[`NumbersEmptyResponse`](Vonage%20Numbers.Type.NumbersEmptyResponse.md)\>

Buy a phone number.

#### Parameters

• **params**: [`NumbersParams`](Vonage%20Numbers.Type.NumbersParams.md)

The parameters for buying a number.

#### Returns

`Promise`\<[`NumbersEmptyResponse`](Vonage%20Numbers.Type.NumbersEmptyResponse.md)\>

A promise that resolves to an empty response or an error response.

#### Example

Buy a phone number
```ts
import { Country } from '@vonage/numbers';
const resp = await numbersClient.buyNumber({
  country: Country.US,
  msisdn: '15555555555'
});

if (resp.errorCode) {
  console.log(`Error: ${resp.errorCodeLabel}`);
} else {
  console.log('Number bought successfully');
}
```

#### Source

[numbers/lib/numbers.ts:148](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/numbers/lib/numbers.ts#L148)

***

### cancelNumber()

> **cancelNumber**(`params`): `Promise`\<[`NumbersEmptyResponse`](Vonage%20Numbers.Type.NumbersEmptyResponse.md)\>

Cancel a phone number.

#### Parameters

• **params**: [`NumbersParams`](Vonage%20Numbers.Type.NumbersParams.md)

The parameters for canceling a number.

#### Returns

`Promise`\<[`NumbersEmptyResponse`](Vonage%20Numbers.Type.NumbersEmptyResponse.md)\>

A promise that resolves to an empty response or an error response.

#### Example

Cancel a phone number

```ts

const resp = await numbersClient.cancelNumber({
 msisdn: '15555555555'
});

if (resp.errorCode) {
  console.log(`Error: ${resp.errorCodeLabel}`);
} else {
  console.log('Number cancled successfully');
}
```

#### Source

[numbers/lib/numbers.ts:184](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/numbers/lib/numbers.ts#L184)

***

### getAvailableNumbers()

> **getAvailableNumbers**(`filter`): `Promise`\<[`NumbersAvailableList`](Vonage%20Numbers.Type.NumbersAvailableList.md)\>

Retrieves a list of available phone numbers based on the provided filter criteria.

#### Parameters

• **filter**: [`NumbersSearchFilter`](Vonage%20Numbers.Type.NumbersSearchFilter.md)

The filter criteria for searching available numbers.

#### Returns

`Promise`\<[`NumbersAvailableList`](Vonage%20Numbers.Type.NumbersAvailableList.md)\>

A promise that resolves to a list of available phone numbers or an error response.

#### Example

Search for available numbers that can send SMS and make voice calls
```ts
import { Country, Feature } from '@vonage/numbers';

const resp = await numbersClient.getAvailableNumbers({
  country: Country.US,
  features: [Feature.SMS, Feature.VOICE],
});

console.log(`There are ${resp.count} numbers available`);

for (const number of resp.numbers) {
  console.log(number.msisdn);
  console.log(number.cost);
  console.log(number.type);
}
```

#### Source

[numbers/lib/numbers.ts:222](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/numbers/lib/numbers.ts#L222)

***

### getOwnedNumbers()

> **getOwnedNumbers**(`filter`?): `Promise`\<[`NumbersOwnedList`](Vonage%20Numbers.Type.NumbersOwnedList.md)\>

Retrieves a list of owned phone numbers based on the provided filter criteria.

#### Parameters

• **filter?**: [`NumbersOwnedFilter`](Vonage%20Numbers.Type.NumbersOwnedFilter.md)

The filter criteria for searching owned numbers.

#### Returns

`Promise`\<[`NumbersOwnedList`](Vonage%20Numbers.Type.NumbersOwnedList.md)\>

A promise that resolves to a list of owned phone numbers or an error response.

#### Example

Search for owned numbers
```ts
const resp = await numbersClient.getOwnedNumbers();
console.log(`There are ${resp.count} numbers owned`);
for (const number of resp.numbers) {
  console.log(number.msisdn);
  console.log(number.type);
}
```

#### Source

[numbers/lib/numbers.ts:264](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/numbers/lib/numbers.ts#L264)

***

### parseResponse()

> `protected` **parseResponse**\<`T`\>(`request`, `response`): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Parses the response based on its content type.

#### Type parameters

• **T**

The expected type of the parsed response data.

#### Parameters

• **request**: [`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)

The request options.

• **response**: `Response`

The raw response from the request.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The parsed response.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`parseResponse`](Vonage%20Server%20Client.Class.Client.md#parseresponse)

#### Source

server-client/dist/client.d.ts:134

***

### prepareBody()

> `protected` **prepareBody**(`request`): `undefined` \| `string`

Prepares the body for the request based on the content type.

#### Parameters

• **request**: [`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)

The request options.

#### Returns

`undefined` \| `string`

- The prepared request body as a string or undefined.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`prepareBody`](Vonage%20Server%20Client.Class.Client.md#preparebody)

#### Source

server-client/dist/client.d.ts:124

***

### prepareRequest()

> `protected` **prepareRequest**(`request`): `Promise`\<[`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)\>

Prepares the request with necessary headers, authentication, and query parameters.

#### Parameters

• **request**: [`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)

The initial request options.

#### Returns

`Promise`\<[`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)\>

- The modified request options.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`prepareRequest`](Vonage%20Server%20Client.Class.Client.md#preparerequest)

#### Source

server-client/dist/client.d.ts:117

***

### sendDeleteRequest()

> **sendDeleteRequest**\<`T`\>(`url`): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Sends a DELETE request to the specified URL.

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

The URL endpoint for the DELETE request.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The response from the DELETE request.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`sendDeleteRequest`](Vonage%20Server%20Client.Class.Client.md#senddeleterequest)

#### Source

server-client/dist/client.d.ts:44

***

### sendFormSubmitRequest()

> **sendFormSubmitRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Sends a POST request with form data to the specified URL.

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**: `Record`\<`string`, `string`\>

Optional payload containing form data to send with the POST request.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The response from the POST request.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`sendFormSubmitRequest`](Vonage%20Server%20Client.Class.Client.md#sendformsubmitrequest)

#### Source

server-client/dist/client.d.ts:52

***

### sendGetRequest()

> **sendGetRequest**\<`T`\>(`url`, `queryParams`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Sends a GET request to the specified URL with optional query parameters.

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

The URL endpoint for the GET request.

• **queryParams?**

Optional query parameters to append to the URL. These should be compatible with Node's URLSearchParams.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The response from the GET request.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`sendGetRequest`](Vonage%20Server%20Client.Class.Client.md#sendgetrequest)

#### Source

server-client/dist/client.d.ts:60

***

### sendPatchRequest()

> **sendPatchRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Sends a PATCH request to the specified URL with an optional payload.

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

The URL endpoint for the PATCH request.

• **payload?**

Optional payload to be sent as the body of the PATCH request.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The response from the PATCH request.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`sendPatchRequest`](Vonage%20Server%20Client.Class.Client.md#sendpatchrequest)

#### Source

server-client/dist/client.d.ts:70

***

### sendPostRequest()

> **sendPostRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Sends a POST request to the specified URL with an optional payload.

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**

Optional payload to be sent as the body of the POST request.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The response from the POST request.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`sendPostRequest`](Vonage%20Server%20Client.Class.Client.md#sendpostrequest)

#### Source

server-client/dist/client.d.ts:80

***

### sendPutRequest()

> **sendPutRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Sends a PUT request to the specified URL with an optional payload.

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

The URL endpoint for the PUT request.

• **payload?**

Optional payload to be sent as the body of the PUT request.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The response from the PUT request.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`sendPutRequest`](Vonage%20Server%20Client.Class.Client.md#sendputrequest)

#### Source

server-client/dist/client.d.ts:90

***

### sendRequest()

> **sendRequest**\<`T`\>(`request`): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Sends a request adding necessary headers, handling authentication, and parsing the response.

#### Type parameters

• **T**

#### Parameters

• **request**: [`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)

The options defining the request, including URL, method, headers, and data.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The parsed response from the request.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`sendRequest`](Vonage%20Server%20Client.Class.Client.md#sendrequest)

#### Source

server-client/dist/client.d.ts:110

***

### sendRequestWithData()

> **sendRequestWithData**\<`T`\>(`method`, `url`, `payload`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Sends a request with JSON-encoded data to the specified URL using the provided HTTP method.

#### Type parameters

• **T**

#### Parameters

• **method**: [`POST`](Vonage%20Vetch.Enumeration.HTTPMethods.md#post) \| [`PUT`](Vonage%20Vetch.Enumeration.HTTPMethods.md#put) \| [`PATCH`](Vonage%20Vetch.Enumeration.HTTPMethods.md#patch)

The HTTP method to be used for the request (only POST, PATCH, or PUT are acceptable).

• **url**: `string`

The URL endpoint for the request.

• **payload?**

Optional payload to be sent as the body of the request, JSON-encoded.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The response from the request.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`sendRequestWithData`](Vonage%20Server%20Client.Class.Client.md#sendrequestwithdata)

#### Source

server-client/dist/client.d.ts:101

***

### updateNumber()

> **updateNumber**(`params`?): `Promise`\<[`NumbersEmptyResponse`](Vonage%20Numbers.Type.NumbersEmptyResponse.md)\>

Updates the settings of a phone number.

#### Parameters

• **params?**: [`NumbersUpdateParams`](Vonage%20Numbers.Type.NumbersUpdateParams.md)

The parameters for updating a phone number.

#### Returns

`Promise`\<[`NumbersEmptyResponse`](Vonage%20Numbers.Type.NumbersEmptyResponse.md)\>

A promise that resolves to an empty response or an error response.

#### Example

```ts
const resp = await numbersClient.updateNumber({
  msisdn: '15555555555',
  voiceCallbackType: 'app',
  voiceCallbackValue: 'APPLICATION_ID',
  voiceStatusCallback: 'https://example.com/webhooks/voice',
});

if (resp.errorCode) {
  console.log(`Error: ${resp.errorCodeLabel}`);
} else {
  console.log('Number bought successfully');
}
```

#### Source

[numbers/lib/numbers.ts:300](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/numbers/lib/numbers.ts#L300)
