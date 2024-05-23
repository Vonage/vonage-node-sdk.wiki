[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / MergedApplication

# Type alias: MergedApplication

> **MergedApplication**: [`Application`](Vonage%20JWT.Type.Application.md) \| [`ApplicationResponse`](Vonage%20JWT.Type.ApplicationResponse.md)

Represents the application with both the `snake_case` and the `camelCase` keys.

## Remarks

This is used for backward compatibility with an earlier release of the SDK
which was not transforming the application correctly.
Using `snake_case` is considered deprecated

## Examples

Create a standalone Application client

```ts
import { Applications } from '@vonage/application';

const applicationClient = new Applications({
 apiKey: VONAGE_API_KEY,
 apiSecret: VONAGE_API_SECRET
});
```

Create an Application client from the Vonage client

```ts
import { Vonage } from '@vonage/server-client';

const vonage = new Vonage({
  apiKey: VONAGE_API_KEY,
  apiSecret: VONAGE_API_SECRET
});

const applicationClient = vonage.application
```

## Source

[applications/lib/applications.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/applications.ts#L44)
