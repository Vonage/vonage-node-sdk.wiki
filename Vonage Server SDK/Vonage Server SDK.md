[**Vonage Server SDK**](index.md) • **Docs**

***

[Documentation](./HOME) / Vonage Server SDK

# Vonage Server SDK

## Classes

### Vonage

Represents the Vonage SDK for interacting with Vonage APIs.

#### Constructors

##### new Vonage()

```ts
new Vonage(credentials, options?): Vonage
```

The credentials used for authentication.

###### Parameters

• **credentials**: [`AuthInterface`](./Vonage%20Auth#authinterface)

The authentication credentials.

• **options?**: [`ConfigParams`](./Vonage%20Server%20Client#configparams)

Optional configuration parameters.

###### Returns

[`Vonage`](./Vonage-Server-SDK.md)

###### Defined in

[vonage.ts:112](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L112)

#### Properties

##### accounts

```ts
accounts: Accounts;
```

Provides access to the Accounts API.

###### Defined in

[vonage.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L35)

##### applications

```ts
applications: Applications;
```

Provides access to the Applications API.

###### Defined in

[vonage.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L40)

##### conversations

```ts
conversations: Conversations;
```

Provides access to the Conversations API.

###### Defined in

[vonage.ts:105](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L105)

##### credentials

```ts
protected credentials: AuthInterface;
```

The credentials used for authentication.

###### Defined in

[vonage.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L25)

##### messages

```ts
messages: Messages;
```

Provides access to the Messages API.

###### Defined in

[vonage.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L45)

##### numberInsights

```ts
numberInsights: NumberInsights;
```

Provides access to the Number Insights API.

###### Defined in

[vonage.ts:50](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L50)

##### numbers

```ts
numbers: Numbers;
```

Provides access to the Numbers API.

###### Defined in

[vonage.ts:55](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L55)

##### options

```ts
protected options: ConfigParams;
```

Optional configuration parameters.

###### Defined in

[vonage.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L30)

##### pricing

```ts
pricing: Pricing;
```

Provides access to the Pricing API.

###### Defined in

[vonage.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L60)

##### redact

```ts
redact: Redact;
```

Provides access to the Redact API.

###### Defined in

[vonage.ts:65](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L65)

##### secrets

```ts
secrets: Secrets;
```

Provides access to the Secrets API.

###### Defined in

[vonage.ts:70](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L70)

##### sms

```ts
sms: SMS;
```

Provides access to the SMS API.

###### Defined in

[vonage.ts:75](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L75)

##### users

```ts
users: Users;
```

Provides access to the Users API.

###### Defined in

[vonage.ts:80](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L80)

##### verify

```ts
verify: Verify;
```

Provides access to the Verify API.

###### Defined in

[vonage.ts:90](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L90)

##### verify2

```ts
verify2: Verify2;
```

Provides access to the Verify V2 API.

###### Defined in

[vonage.ts:85](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L85)

##### video

```ts
video: Video;
```

Provides access to the Video API.

###### Defined in

[vonage.ts:100](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L100)

##### voice

```ts
voice: Voice;
```

Provides access to the Voice API.

###### Defined in

[vonage.ts:95](https://github.com/Vonage/vonage-node-sdk/blob/96450dd266c6f21f25738ec0ac42ba24fdbd3851/packages/server-sdk/lib/vonage.ts#L95)
