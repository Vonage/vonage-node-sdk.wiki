[**Vonage Server SDK**](index.md)

***

[Documentation](./HOME) / Vonage Server SDK

# Vonage Server SDK

## Classes

### Vonage

Defined in: [vonage.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L21)

Represents the Vonage SDK for interacting with Vonage APIs.

#### Constructors

##### new Vonage()

```ts
new Vonage(credentials, options?): Vonage
```

Defined in: [vonage.ts:112](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L112)

The credentials used for authentication.

###### Parameters

###### credentials

[`AuthInterface`](./Vonage%20Auth#authinterface)

The authentication credentials.

###### options?

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

Optional configuration parameters.

###### Returns

[`Vonage`](./Vonage-Server-SDK.md)

#### Properties

##### accounts

```ts
accounts: Accounts;
```

Defined in: [vonage.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L35)

Provides access to the Accounts API.

##### applications

```ts
applications: Applications;
```

Defined in: [vonage.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L40)

Provides access to the Applications API.

##### conversations

```ts
conversations: Conversations;
```

Defined in: [vonage.ts:105](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L105)

Provides access to the Conversations API.

##### credentials

```ts
protected credentials: AuthInterface;
```

Defined in: [vonage.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L25)

The credentials used for authentication.

##### messages

```ts
messages: Messages;
```

Defined in: [vonage.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L45)

Provides access to the Messages API.

##### numberInsights

```ts
numberInsights: NumberInsights;
```

Defined in: [vonage.ts:50](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L50)

Provides access to the Number Insights API.

##### numbers

```ts
numbers: Numbers;
```

Defined in: [vonage.ts:55](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L55)

Provides access to the Numbers API.

##### options

```ts
protected options: ConfigParams;
```

Defined in: [vonage.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L30)

Optional configuration parameters.

##### pricing

```ts
pricing: Pricing;
```

Defined in: [vonage.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L60)

Provides access to the Pricing API.

##### redact

```ts
redact: Redact;
```

Defined in: [vonage.ts:65](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L65)

Provides access to the Redact API.

##### secrets

```ts
secrets: Secrets;
```

Defined in: [vonage.ts:70](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L70)

Provides access to the Secrets API.

##### sms

```ts
sms: SMS;
```

Defined in: [vonage.ts:75](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L75)

Provides access to the SMS API.

##### users

```ts
users: Users;
```

Defined in: [vonage.ts:80](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L80)

Provides access to the Users API.

##### verify

```ts
verify: Verify;
```

Defined in: [vonage.ts:90](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L90)

Provides access to the Verify API.

##### verify2

```ts
verify2: Verify2;
```

Defined in: [vonage.ts:85](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L85)

Provides access to the Verify V2 API.

##### video

```ts
video: Video;
```

Defined in: [vonage.ts:100](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L100)

Provides access to the Video API.

##### voice

```ts
voice: Voice;
```

Defined in: [vonage.ts:95](https://github.com/Vonage/vonage-node-sdk/blob/841b7f33356b1f20fab16aa455ad21ba7d062105/packages/server-sdk/lib/vonage.ts#L95)

Provides access to the Voice API.
