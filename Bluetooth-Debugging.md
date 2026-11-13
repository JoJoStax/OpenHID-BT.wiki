# Bluetooth Debugging & Contributing Device Support

Want to help confirm or add support for your Bluetooth headphones, earbuds, or headset?
OpenHID/BT includes built-in BlueZ GATT inspection tools so you can capture services, characteristics, and live notifications without extra scripts.

## Commands

```sh
# Scan / list paired and nearby Bluetooth devices with BlueZ metadata
openhid bt scan

# Inspect GATT services, characteristics, UUIDs, flags, and descriptors
openhid bt inspect <MAC_OR_NAME>

# Read a specific GATT characteristic (or all readable ones)
openhid bt read <MAC_OR_NAME> <CHAR_UUID>

# Write hex bytes to a GATT characteristic
openhid bt write <MAC_OR_NAME> <CHAR_UUID> <HEX_BYTES>

# Subscribe and stream live GATT notifications
openhid bt watch <MAC_OR_NAME> <CHAR_UUID>
```

## Submitting a New Device or Confirming an Existing One

1. Run `openhid bt inspect <MAC_OR_NAME>` while your headset/earbuds are connected.
2. Optionally capture notifications with `openhid bt watch` while toggling ANC, EQ, or lighting from a phone or physical buttons.
3. Open a [GitHub Issue](https://github.com/JoJoStax/OpenHID-BT/issues/new) with the output, your exact device model name, and what worked or didn't work.
