## Building your own package

The QuantumHub SDK allows you to easily create your own integrations for QuantumHub.

### Installation

```bash
npm install -d quantumhub-sdk
```

### How to get started

In the root of your project, we are relying on YAML configuration files, to get started.

Check out our [example device configuration here](https://github.com/sorted-bits/test-device/blob/main/example-device.yaml).

This file defines the device and its capabilities.

**Package configuration**
```yaml
package:
  name: example-device
  version: 1.0.0
  description: QuantumHub module for testing the integration
  author: Wim Haanstra
  entry: example-device/example-device.ts
```

Most fields of this part of the file are pretty self-explanatory. The `entry` field is the main entry file of your integration. This file should `export default` a class that implements the `Device` interface.

**Attributes configuration**

In the device configuration, you can define multiple attributes. Each attribute has a type, which determines the capabilities of the attribute.

```yaml
attributes:
  time:
    name: Time
    type: sensor
```

Check out the [full list of attributes here](Attributes).

### Device Interface

### constructor