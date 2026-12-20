# Buck Monitor Web

Web clone of Buck Monitor 2.0 for the STM32F411 closed-loop buck converter with ESP32-C3 MQTT bridge.

## Deploy

This is a static site. Import the repository into Vercel and deploy with the default settings. No build command or environment variable is required.

## MQTT

Default broker:

```text
wss://o7d0fdd1.ala.asia-southeast1.emqxsl.com:8084/mqtt
```

Default username: `dashboard-buck01`

The MQTT password is entered in the browser at runtime and is not stored in this repository or in browser storage.

Remote commands are intentionally limited to `ON`, `OFF`, `CLR`, `VSET`, `ILIM`, `SLEW`, `GET`, and `PING`. The STM32 remains the gatekeeper for validation, clamps, and protection.

## Simulation

Switch Mode to Simulation to test the interface without hardware or broker credentials.
