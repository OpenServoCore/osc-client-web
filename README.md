# osc-client-web

Browser bindings for [osc-client](https://github.com/OpenServoCore/osc-client). A web page uses them to reach an OpenServoCore USB adapter over WebUSB and drive the servos on its bus. The npm package `@openservocore/client` is built from this crate with [wasm-pack](https://github.com/rustwasm/wasm-pack), with generated TypeScript declarations. [osc-web](https://github.com/OpenServoCore/osc-web) is the app that uses it.

## Getting started

WebUSB exists only in Chromium-based browsers. The build needs the Rust nightly toolchain with the `wasm32-unknown-unknown` target, and `wasm-pack`.

```sh
wasm-pack build --target web --out-dir pkg
```

An app takes the package as a local path dependency until it is published:

```json
"@openservocore/client": "file:../osc-client-web"
```

## License

MIT or Apache-2.0, at the user's option.
