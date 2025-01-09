[**Vonage Vetch**](index.md)

***

[Documentation](./HOME) / Vonage Vetch

# Vonage Vetch

## Enumerations

### ContentType

Defined in: [packages/vetch/lib/enums/contentType.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/enums/contentType.ts#L9)

Enum representing possible MIME types for the 'content-type' HTTP header that
Vonage API's could accept.

Note: Most of the APIs will only accept `application/json`.  Please refer
to the specific API documentation to determine if another content type is
accepted

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="csv"></a> `CSV` | `"text/csv"` | Represents the MIME type for CSV data. | [packages/vetch/lib/enums/contentType.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/enums/contentType.ts#L20) |
| <a id="form_urlencoded"></a> `FORM_URLENCODED` | `"application/x-www-form-urlencoded"` | Represents the MIME type for URL-encoded form data. | [packages/vetch/lib/enums/contentType.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/enums/contentType.ts#L14) |
| <a id="json"></a> `JSON` | `"application/json"` | Represents the MIME type for JSON data. | [packages/vetch/lib/enums/contentType.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/enums/contentType.ts#L11) |
| <a id="xml"></a> `XML` | `"application/xml"` | Represents the MIME type for XML data. | [packages/vetch/lib/enums/contentType.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/enums/contentType.ts#L17) |

***

### HTTPMethods

Defined in: [packages/vetch/lib/enums/HTTPMethods.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/enums/HTTPMethods.ts#L4)

Enum representing the HTTP methods that can be used for Vonage API requests.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="delete"></a> `DELETE` | `"DELETE"` | Represents an HTTP DELETE request. | [packages/vetch/lib/enums/HTTPMethods.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/enums/HTTPMethods.ts#L12) |
| <a id="get"></a> `GET` | `"GET"` | Represents an HTTP GET request. | [packages/vetch/lib/enums/HTTPMethods.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/enums/HTTPMethods.ts#L6) |
| <a id="patch"></a> `PATCH` | `"PATCH"` | Represents an HTTP PATCH request. | [packages/vetch/lib/enums/HTTPMethods.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/enums/HTTPMethods.ts#L18) |
| <a id="post"></a> `POST` | `"POST"` | Represents an HTTP POST request. | [packages/vetch/lib/enums/HTTPMethods.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/enums/HTTPMethods.ts#L9) |
| <a id="put"></a> `PUT` | `"PUT"` | Represents an HTTP PUT request. | [packages/vetch/lib/enums/HTTPMethods.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/enums/HTTPMethods.ts#L15) |

***

### ~~ResponseTypes~~

Defined in: [packages/vetch/lib/enums/responseTypes.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/enums/responseTypes.ts#L7)

#### Deprecated

Enum representing the expected response types for API requests. This was
originaly used to set what the expected response type will be. It is better
to use the content-type header from the response to decode properly.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="json-1"></a> `json` | `"json"` | Represents a JSON-formatted response. | [packages/vetch/lib/enums/responseTypes.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/enums/responseTypes.ts#L11) |
| <a id="stream"></a> `stream` | `"stream"` | Represents a stream response, typically for handling large data or files. | [packages/vetch/lib/enums/responseTypes.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/enums/responseTypes.ts#L16) |
| <a id="text"></a> `text` | `"text"` | Represents a plain text response. | [packages/vetch/lib/enums/responseTypes.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/enums/responseTypes.ts#L21) |

## Classes

### VetchError

Defined in: [packages/vetch/lib/errors/vetchError.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/errors/vetchError.ts#L15)

Class representing an error from a Vetch API request. Extends the built-in
Error class and adds additional properties related to the API request and
response.

#### Template

The type of the data payload in the VetchResponse, expected to be an object that has been decoded from JSON or WebForm.

#### Extends

- `Error`

#### Constructors

##### new VetchError()

```ts
new VetchError(
   message, 
   options, 
   response?): VetchError
```

Defined in: [packages/vetch/lib/errors/vetchError.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/errors/vetchError.ts#L27)

Creates an instance of VetchError.

###### Parameters

###### message

`string`

The error message.

###### options

[`VetchOptions`](./Vonage-Vetch.md)

Configuration options for the API request.

###### response?

`Response`

Configuration options for the API request.

###### Returns

[`VetchError`](./Vonage-Vetch.md)

###### Overrides

```ts
Error.constructor
```

#### Properties

##### cause?

```ts
optional cause: unknown;
```

Defined in: node\_modules/typescript/lib/lib.es2022.error.d.ts:24

###### Inherited from

```ts
Error.cause
```

##### code?

```ts
optional code: string;
```

Defined in: [packages/vetch/lib/errors/vetchError.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/errors/vetchError.ts#L16)

An optional error code.

##### config

```ts
config: VetchOptions;
```

Defined in: [packages/vetch/lib/errors/vetchError.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/errors/vetchError.ts#L17)

Configuration options for the API request.

##### message

```ts
message: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1077

###### Inherited from

```ts
Error.message
```

##### name

```ts
name: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

###### Inherited from

```ts
Error.name
```

##### response?

```ts
optional response: Response;
```

Defined in: [packages/vetch/lib/errors/vetchError.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/errors/vetchError.ts#L18)

The API response that resulted in the error.

##### stack?

```ts
optional stack: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1078

###### Inherited from

```ts
Error.stack
```

##### prepareStackTrace()?

```ts
static optional prepareStackTrace: (err, stackTraces) => any;
```

Defined in: node\_modules/@types/node/globals.d.ts:143

Optional override for formatting stack traces

###### Parameters

###### err

`Error`

###### stackTraces

`CallSite`[]

###### Returns

`any`

###### See

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

###### Inherited from

```ts
Error.prepareStackTrace
```

##### stackTraceLimit

```ts
static stackTraceLimit: number;
```

Defined in: node\_modules/@types/node/globals.d.ts:145

###### Inherited from

```ts
Error.stackTraceLimit
```

#### Methods

##### captureStackTrace()

```ts
static captureStackTrace(targetObject, constructorOpt?): void
```

Defined in: node\_modules/@types/node/globals.d.ts:136

Create .stack property on a target object

###### Parameters

###### targetObject

`object`

###### constructorOpt?

`Function`

###### Returns

`void`

###### Inherited from

```ts
Error.captureStackTrace
```

## Type Aliases

### Headers

```ts
type Headers = object;
```

Defined in: [packages/vetch/lib/types/headers.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/types/headers.ts#L7)

Interface representing HTTP headers as a string-keyed object. Each property
represents a header name, and the associated value can be a string or an
array of strings. Includes optional 'authorization' and 'content-type'
properties with restricted possible values for 'content-type'.

#### Index Signature

```ts
[index: string]: string
```

***

### VetchOptions

```ts
type VetchOptions = object;
```

Defined in: [packages/vetch/lib/types/vetchOptions.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/types/vetchOptions.ts#L7)

Options to configure the Vetch request.

#### Type declaration

##### appendUserAgent?

```ts
optional appendUserAgent: string;
```

Additional user agent string to append.

##### ~~body?~~

```ts
optional body: Record<string, string | readonly string[]> | string;
```

###### Deprecated

Use 'data' instead of 'body'

##### checkStatus()?

```ts
optional checkStatus: (status) => boolean;
```

A function to check the response status.

###### Parameters

###### status

`number`

###### Returns

`boolean`

##### data?

```ts
optional data: Record<string, string | readonly string[]> | string;
```

Request body data. Use 'data' instead of 'body' for newer implementations.

##### headers?

```ts
optional headers: Headers;
```

The headers to be sent with the request.

##### method

```ts
method: HTTPMethods;
```

The HTTP method to use for the request, e.g., GET, POST, etc.

##### params?

```ts
optional params: Record<string, string | readonly string[]>;
```

Query parameters for the request.

##### ~~responseType?~~

```ts
optional responseType: ResponseTypes;
```

Expected response type.

###### Deprecated

`ResponseTypes` is deprecated and will be removed in future versions.

##### timeout?

```ts
optional timeout: number;
```

Time in milliseconds to wait for the request to complete.

##### type

```ts
type: ContentType;
```

The content type for the request, e.g., JSON, WebForm, etc.

##### url

```ts
url: string;
```

The URL endpoint for the request.

***

### ~~VetchPromise\<T\>~~

```ts
type VetchPromise<T> = Promise<VetchResponse<T>>;
```

Defined in: [packages/vetch/lib/types/vetchPromise.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/types/vetchPromise.ts#L12)

Type representing a promise that resolves with a standardized Vetch API
response. Vetch ("Vonage Fetch") ensures a consistent API response
structure, irrespective of the HTTP adapter utilized by the developer.

#### Type Parameters

• **T**

The type of the data payload in the VetchResponse, expected to be an object that has been decoded from JSON or WebForm.

#### Deprecated

***

### VetchResponse\<T\>

```ts
type VetchResponse<T> = object;
```

Defined in: [packages/vetch/lib/types/vetchResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/436ace13fc0d6189462f47008700e029a4465064/packages/vetch/lib/types/vetchResponse.ts#L9)

Represents the response returned by a Vetch request.

#### Type Parameters

• **T**

The type of the response data.

#### Type declaration

##### config

```ts
config: VetchOptions;
```

The configuration options used for the request.

##### data

```ts
data: T;
```

The parsed response data.

##### headers

```ts
headers: Headers;
```

The response headers.

##### request

```ts
request: VetchOptions;
```

The configuration options for the request (same as 'config').

##### status

```ts
status: number;
```

The HTTP status code of the response.

##### statusText

```ts
statusText: string;
```

The HTTP status text of the response.
