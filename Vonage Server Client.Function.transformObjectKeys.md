[**Vonage Server Client**](Vonage%20Server%20Client/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Server Client](Vonage%20Server%20Client/README.md) / transformObjectKeys

# Function: transformObjectKeys()

> **transformObjectKeys**(`transformFn`, `objectToTransform`, `deep`?, `preserve`?): `Record`\<`string` \| `number`, `unknown`\>

Transforms the keys of an object based on a provided transformation function.

## Parameters

• **transformFn**: [`TransformFunction`](Vonage%20Server%20Client.Type.TransformFunction.md)

The function to transform the object's keys.

• **objectToTransform**: `Record`\<`string` \| `number`, `unknown`\>

The object whose keys are to be transformed.

• **deep?**: `boolean`= `false`

Whether to deeply transform nested object keys.

• **preserve?**: `boolean`= `false`

Whether to preserve the original object's keys.

## Returns

`Record`\<`string` \| `number`, `unknown`\>

A new object with transformed keys.

## Source

[packages/server-client/lib/transformers.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/transformers.ts#L19)
