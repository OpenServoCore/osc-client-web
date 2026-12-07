# osc-client-web

[![CI](https://github.com/OpenServoCore/osc-client-web/actions/workflows/ci.yml/badge.svg)](https://github.com/OpenServoCore/osc-client-web/actions/workflows/ci.yml)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

osc-client-web lets a web page drive [OpenServoCore](https://github.com/OpenServoCore) smart servos through the OSC USB adapter, over WebUSB.

The OSC USB adapter connects a computer to a bus of servos. It runs on a WCH-LinkE debug probe with the [osc-adapter-ch32](https://github.com/OpenServoCore/osc-adapter-ch32) firmware. [osc-client](https://github.com/OpenServoCore/osc-client) is the Rust client library for the adapter. osc-client-web is osc-client built to WebAssembly, with TypeScript declarations. A page connects to the adapter, finds the servos on the bus and reads, writes, saves and updates them, with the same calls a desktop program has. The package is `@openservocore/client`, and [osc-web](https://github.com/OpenServoCore/osc-web) is the app built on it.

## Highlights

- The calls of osc-client in the browser: discovery, ids and bus rates, register reads and writes, saving to the servo's flash, telemetry and the servo firmware update.
- Generated TypeScript declarations for every call and every value that crosses into the page.
- A simulated adapter and servo fleet inside the package, so an app and its tests run with no hardware.
- WebUSB exists only in Chromium-based browsers, such as Chrome and Edge. Firefox and Safari cannot open the adapter.

## Getting started

The package is not on npm. It is built from a clone of this repository with the commands below. The build needs the Rust nightly toolchain, the `wasm32-unknown-unknown` target and [wasm-pack](https://github.com/rustwasm/wasm-pack) (`cargo install wasm-pack`). The repository's `rust-toolchain.toml` selects the nightly toolchain.

```sh
git clone https://github.com/OpenServoCore/osc-client-web
cd osc-client-web
rustup target add wasm32-unknown-unknown
wasm-pack build --target web --out-dir pkg
```

An app takes the built package as a local path dependency in its `package.json`. The repository's own `package.json` points into `pkg/`, so the dependency names the clone. In this example the clone is next to the app:

```json
"@openservocore/client": "file:../osc-client-web"
```

Then `npm install` in the app links it.

This code finds the bus rate and lists every servo on the bus. `requestDevice` opens the browser's device picker, so the page calls it from a user gesture, such as a click:

```ts
import init, { OscClient, requestDevice } from "@openservocore/client";

await init();
const client = await OscClient.connect(await requestDevice());
// Finds the rate the servos run at and moves the adapter to it.
const rate = await client.findBusBaud();
console.log("bus rate", rate);
for (const servo of await client.discover()) {
  const ping = await client.ping(servo.id);
  console.log(servo.id, servo.uid, ping.model);
}
```

`OscClient.fake([1, 2])` in place of `OscClient.connect(...)` opens a simulated adapter with servos 1 and 2.

A Rust crate built to WebAssembly that uses these bindings takes them from git:

```toml
[dependencies]
osc-client-web = { git = "https://github.com/OpenServoCore/osc-client-web", branch = "main" }
```

## Feature flags

| Feature | Default | What it adds |
|---|---|---|
| `fake` | on | `OscClient.fake` and `OscClient.fakeWithTracks`: a simulated adapter and servo fleet inside the package. `wasm-pack build --target web --out-dir pkg -- --no-default-features` builds the package without it. |

## Concepts

**Descriptors.** A servo's control table layout depends on its model and firmware version. The calls that decode registers by name take a `Descriptor`. A `Descriptor` is parsed from the descriptor JSON in [osc-servo-abi](https://github.com/OpenServoCore/osc-servo-abi). A `Registry` holds several descriptors and picks the one for the model and firmware a servo reports.

**One owner for the adapter.** A WebUSB device has one owner at a time. `release` closes the device and lends it to another module, such as the identification run of [osc-ident-web](https://github.com/OpenServoCore/osc-ident-web). Every call then answers "released" until `reclaim` opens the device again and starts a new session.

**Identification inputs.** `validateProfile`, `validatePolicy`, `resolvePreview` and `migrate` check a servo profile and a tuning policy with the rules and the messages of [osc-ident](https://github.com/OpenServoCore/osc-ident). A page uses them before it starts a run with [osc-ident-web](https://github.com/OpenServoCore/osc-ident-web).

**The simulated fleet.** The simulated servos run inside the package and answer every call as servos on a real bus do. Each servo's UID is derived from its id, so the same roster always discovers the same UIDs. `fakeWithTracks` takes options per servo. With them, a servo can start in its bootloader, come fresh from the factory or play back a recorded telemetry track. `tools/track-from-capture.mjs` makes a track from a telemetry capture.

## Further reading

- `pkg/osc_client_web.d.ts`, generated by the build: every call and type, with its docs.
- [osc-client](https://github.com/OpenServoCore/osc-client): the library that this package is built from, with the full account of each job.
- [osc-web](https://github.com/OpenServoCore/osc-web): a complete app on this package.
- [The OSC adapter protocol](https://github.com/OpenServoCore/osc-adapter-protocol/blob/main/docs/specification.md) and the [OSC protocol](https://github.com/OpenServoCore/osc-protocol/blob/main/docs/specification.md): what goes over USB and over the servo bus.

## Contributing

There is no separate contributing guide. CI runs these checks on every pull request, with nightly Rust and the `wasm32-unknown-unknown` target, and they can be run locally first:

```sh
cargo fmt --all -- --check
cargo clippy --target wasm32-unknown-unknown -- -D warnings
cargo test
wasm-pack build --target web --out-dir pkg
```

`cargo test` runs on the computer itself and covers the parts that do not need WebUSB.

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or [MIT license](LICENSE-MIT) at your option.

Unless stated otherwise, any contribution submitted for inclusion in this work is licensed as above, without any additional terms or conditions.
