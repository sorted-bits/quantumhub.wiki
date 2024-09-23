# Attributes

This is the list of attributes that you can define in your device configuration.

## Base Attribute
Every other attribute type extends this attribute.

```javascript
key: string;
type: DeviceType;
name: string;
device_class?: DeviceClass; // Optional
unit_of_measurement?: string; // Optional
state_class?: string; // Optional
```

## Button
This will create a button that can be pressed. Once the button is pressed your device will receive an event on the `onButtonPressed?(attribute: ButtonAttribute): Promise<void>` method.

```javascript
payload_press: string;
```

## Scene
This will create a scene that can be triggered. Once the scene is triggered your device will receive an event on the `onSceneTriggered?(attribute: SceneAttribute): Promise<void>` method.

```javascript
payload_on: string;
```

## DeviceTracker
This will create a device tracker which exposes a location to Home Assistant. You can update the location of the device using the `setAttributeValue(attribute: string, value: any): Promise<void>` method on the [`Provider`](https://github.com/sorted-bits/quantumhub-sdk/blob/main/src/interfaces/provider.ts) your device receives in the constructor.

```javascript
source_type?: 'gps' | 'router' | 'bluetooth' | 'bluetooth_le';
```

## Switch
This will create a switch that can be turned on or off. When the switch is turned on or off, the device will receive an event on the `onSwitchChanged?(attribute: SwitchAttribute, value: boolean): Promise<void>` method.

```javascript
payload_on: string;
payload_off: string;
optimistic: boolean;
```

## Number
This will create a number that can be changed. When the number is changed, the device will receive an event on the `onNumberChanged?(attribute: NumberAttribute, value: number): Promise<void>` method.

```javascript
min: number; // Minimum value
max: number; // Maximum value
step: number; // Step size
```

## Select
This will create a select that can be changed. When the select is changed, the device will receive an event on the `onSelectChanged?(attribute: SelectAttribute, value: string): Promise<void>` method.

The values you are able to select are defined in the `options` array.

```javascript
optimistic: boolean;
options: string[];
```

## Climate
This will create a climate device that can be controlled. When things like the temperature, fan mode, swing mode, preset mode, and humidity are changed, the device will receive the corresponding events once those values are changed from within Home Assistant.

```javascript
optimistic: boolean;
has_fanmode: boolean;
has_swingmode: boolean;
has_presetmode: boolean;
has_humidity_control: boolean;
payload_on: string;
payload_off: string;
```
