# wdk-doctor-app

A worklet console for the Wallet Development Kit. Plug any bundle of WDK packages into the worklet and poke at whatever is in it, without writing a throwaway app per package.

> Status: in progress. The repository is public; the code is not here yet.

## Why

WDK packages run inside a worklet: a separate thread that holds one bundle of many packages. The React Native starter is a useful host for that worklet, but it is not a doctor: its screens are hardwired to one bundle and the worklet lifecycle is hidden. When you build or review a package, you need to see the worklet itself.

The idea comes from [bare-mobile-doctor](https://github.com/holepunchto/bare-mobile-doctor). WDK differs in one way that matters: one worklet, many packages and modules in a single bundle, so the console addresses them by name.

## Who it is for

- The WDK team, to dogfood and debug core packages in the real worklet stack.
- Contributor teams, to prove a module works inside the worklet before submitting it.

## What you get

- Worklet controls: start, stop, reload.
- Two JSON consoles: `callMethod` for wallet accounts, `callModule` for protocol and other modules. Type a call, read the reply.
- A default fixture bundle with one wallet package, so the first run already does something.

## How it will work

1. Clone, `npm install`.
2. Fill two configs before bundling:
   - `wdk.config.js`: which packages to pack (build time).
   - a runtime JSON keyed by the same package names: RPC URLs, chain ids, `storagePath`, and so on.
   - `.env` for secrets.
3. `wdk-worklet-bundler generate`.
4. Run on a simulator, iOS or Android.
5. Init WDK with a throwaway seed, or import one.
6. Iterate: change a package or its config, regenerate, reload. Native addons (`preloadModules`) need a native rebuild.

## Related

- [wdk-worklet-bundler](https://github.com/tetherto/wdk-worklet-bundler): packs the bundle this app loads.
- [pear-wrk-wdk](https://github.com/tetherto/pear-wrk-wdk): the worklet runtime.
- [wdk-starter-react-native](https://github.com/tetherto/wdk-starter-react-native): the showcase wallet, a full app on the same stack.
