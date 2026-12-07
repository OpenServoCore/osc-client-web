# Changelog

## 0.1.0 (unreleased)

The first release.

- `OscClient`: osc-client in the browser over WebUSB, with TypeScript declarations, built as the npm package `@openservocore/client`.
- Version 1 of the OSC adapter protocol. `requestDevice` offers only devices with the protocol's interface (class `ff`, subclass `4f`, protocol `00`), and `adapterInfo` reports the adapter's protocol version.
- The `fake` feature, on by default, builds in `OscClient.fake`: a simulated adapter and fleet in the wasm module, for the app and its browser tests with no hardware.
- The descriptor surface, the firmware install, the UID helpers and the telemetry row check.
- The input checks of osc-ident-config: `validateProfile`, `validatePolicy`, `resolvePreview` and `migrate`.
