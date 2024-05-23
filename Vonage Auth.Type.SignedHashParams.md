[**Vonage Auth**](Vonage%20Auth/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Auth](Vonage%20Auth/README.md) / SignedHashParams

# Type alias: SignedHashParams

> **SignedHashParams**: `object`

Represents the parameters required for generating a signed hash.

## Type declaration

### algorithm

> **algorithm**: [`AlgorithmTypes`](Vonage%20Auth.Enumeration.AlgorithmTypes.md)

Specifies the algorithm type used for signing the hash. Utilizes the
algorithm types defined in the `AlgorithmTypes` enum.

### secret

> **secret**: `string`

The secret key used to sign the hash, ensuring the integrity and
authenticity of the message. It should be kept private and secure.

## Source

[packages/auth/lib/types/SignedHashParams.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/types/SignedHashParams.ts#L7)
