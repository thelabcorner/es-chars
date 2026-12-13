# ESCHARS

Native character and byte operations for ExtendScript. Call `ESCHARS.load()` before any other method. There is no JavaScript fallback. A pure-JS loop over a large string wedges the host: 64K can succeed, 128K and above can hang the engine.

Version 1.2.0. License GPL-3.0-or-later.

## Do not

- Do not send NUL through the string channel. It truncates the payload.
- Do not send lone surrogates (`U+D800`–`U+DFFF`) through the UTF-8 boundary. Move arbitrary bytes as 512-character hex with `translate`.
- Do not rely on code 20 as a named header constant. No public ESABI header in this package defines `kESErrBadArgumentList`; treat 20 as an undocumented legacy number, not an API guarantee.

## Build and test

```bash
npm run build
npm run build:accel
npm run build:native
npm test
npm run typecheck
npm run live-verify
```

`build:accel` passes `--accel`. Node 18 or newer.

## Call these

`load`, `unload`, `isLoaded`, `version`, `bindings`, `charCodeAt`, `fromCharCode`, `packBytes`, `unpackBytes`, `hexEncode`, `hexDecode`, `crc32`, `fnv1a32`, `translate`, `b64encode`, `b64decode`, `b64ToHex`, `trimModern`, `trimModernLeft`, `trimModernRight`, `trimModernBounds`.

`ERR` values defined here: `NOT_LOADED` 1000, `NOT_FOUND` 1001, `UNSUPPORTED` 1002, `BINDING` 1003, `NATIVE_TOO_LARGE` 10001, `NATIVE_SURROGATE` 10002, `NATIVE_BAD_HEX` 10003.

The native CLI is not a flag parser. It reads a command name from stdin, then a length-prefixed frame. Frames longer than 64 MiB are rejected. Command names match the methods above.

## Bundle

`dist/ESCHARS.manifest.json` is an ESPACK manifest: `format` is `espack-manifest`, `version` is 2, `bundleName` is `eschars`, libraries are `esb64` then `eschars`, and the activation global is `ESCHARS`.
