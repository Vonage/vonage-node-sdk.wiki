[**Vonage Server SDK**](index.md) • **Docs**

***

[Documentation](../packages.md) / Vonage Server SDK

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

• **credentials**: [`AuthInterface`](../Vonage%20Auth/globals.md#authinterface)

The authentication credentials.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/globals.md#configparams)

Optional configuration parameters.

###### Returns

[`Vonage`](globals.md#vonage)

###### Source

[vonage.ts:112](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L112)

#### Properties

##### accounts

```ts
accounts: Accounts;
```

Provides access to the Accounts API.

###### Source

[vonage.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L35)

##### applications

```ts
applications: Applications;
```

Provides access to the Applications API.

###### Source

[vonage.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L40)

##### conversations

```ts
conversations: Conversations;
```

Provides access to the Conversations API.

###### Source

[vonage.ts:105](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L105)

##### credentials

```ts
protected credentials: AuthInterface;
```

The credentials used for authentication.

###### Source

[vonage.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L25)

##### messages

```ts
messages: Messages;
```

Provides access to the Messages API.

###### Source

[vonage.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L45)

##### numberInsights

```ts
numberInsights: NumberInsights;
```

Provides access to the Number Insights API.

###### Source

[vonage.ts:50](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L50)

##### numbers

```ts
numbers: Numbers;
```

Provides access to the Numbers API.

###### Source

[vonage.ts:55](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L55)

##### options

```ts
protected options: ConfigParams;
```

Optional configuration parameters.

###### Source

[vonage.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L30)

##### pricing

```ts
pricing: Pricing;
```

Provides access to the Pricing API.

###### Source

[vonage.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L60)

##### redact

```ts
redact: Redact;
```

Provides access to the Redact API.

###### Source

[vonage.ts:65](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L65)

##### secrets

```ts
secrets: Secrets;
```

Provides access to the Secrets API.

###### Source

[vonage.ts:70](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L70)

##### sms

```ts
sms: SMS;
```

Provides access to the SMS API.

###### Source

[vonage.ts:75](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L75)

##### users

```ts
users: Users;
```

Provides access to the Users API.

###### Source

[vonage.ts:80](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L80)

##### verify

```ts
verify: Verify;
```

Provides access to the Verify API.

###### Source

[vonage.ts:90](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L90)

##### verify2

```ts
verify2: Verify2;
```

Provides access to the Verify V2 API.

###### Source

[vonage.ts:85](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L85)

##### video

```ts
video: Video;
```

Provides access to the Video API.

###### Source

[vonage.ts:100](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L100)

##### voice

```ts
voice: Voice;
```

Provides access to the Voice API.

###### Source

[vonage.ts:95](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/server-sdk/lib/vonage.ts#L95)
