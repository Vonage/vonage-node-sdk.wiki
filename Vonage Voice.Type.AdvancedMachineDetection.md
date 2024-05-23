[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / AdvancedMachineDetection

# Type alias: AdvancedMachineDetection

> **AdvancedMachineDetection**: `object`

Represents advanced settings for machine detection during a call, including
behavior, mode, and optional beep timeout.

## Type declaration

### beepTimeout?

> `optional` **beepTimeout**: `number`

(Optional) The timeout duration (in seconds) for detecting a beep during
machine detection.

### behavior

> **behavior**: [`MachineDetectionBehavior`](Vonage%20Voice.Enumeration.MachineDetectionBehavior.md)

The behavior to follow when machine detection occurs.

### mode

> **mode**: [`AdvancedMachineDetectionMode`](Vonage%20Voice.Enumeration.AdvancedMachineDetectionMode.md)

The mode of advanced machine detection.

## Source

[voice/lib/types/AdvancedMachineDetection.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/AdvancedMachineDetection.ts#L10)
