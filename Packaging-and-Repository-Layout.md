# Packaging and Repository Layout

[Wiki home](Home) · [Project repository](https://github.com/hudec-iot/rtbus)

## Release Packaging

Release CI calls `make -C tools/scripts package` and fetches the published `package-index/package_rtbus_index.json`
before generating the next index. It retains previous platform versions and
tool versions/hosts, replacing only matching platform architecture/version
and tool name/version/host entries. Fetch or JSON validation failures abort
publication rather than overwrite the index without its history.

The packaging script accepts `--previous-index-url URL` or
`--previous-index PATH` for this merge. Without either option, local packaging
still generates a standalone index. Release runs are serialized around the
shared index update.

The Makefile stages this repository as a local Arduino package at:

```text
.arduino/package/hardware/rtbus/rtduo
```

Main source areas:

- `cores/`: RTDuo core implementations and profile-owned Zephyr config.
- `variants/`: Arduino variant headers.
- `libraries/`: Arduino libraries and examples.
- `system/framework/abi/include/`: shared ABI version, slots, events, and data layouts.
- `system/framework/include/`: application API declarations, wrappers, and shared
  definitions, including `runtime_macro.h` for the public-key size.
- `system/make/`: shared build configuration, board selection, Arduino,
  flash, CI, and native GCC rules.
- `system/startup.S`: application entry and ABI call thunks.
- `system/header.c`: host-side image packer; the SDK TCC compiles the packer
  and its bundled P-256/SHA-256 source in Docker or Arduino IDE.
- `system/key/key_store.c`: host-side Intel HEX output and runtime HEX checks,
  shared by the packer and J-Link helper; it is not compiled into runtime.
- `system/ymodem_upload.c`: application upload tooling.
- `tools/`: host-side container and packaging tools.
- `tools/scripts/Makefile`: release package/index generation invoked by GitHub Actions.
- `system/make/docker.mk`: shared builder image and container execution settings.
- `cores/<profile>/Makefile`: native application container entry point.
- `zephyr/runtime/`: thin Zephyr runtime application.
- `zephyr/modules/rtbus/`: RTBus subsystem implementation.

## Signing Assets

`RTBUS_KEY_PUBLIC_SIZE` is defined in
`system/framework/include/runtime_macro.h`. The host packer, J-Link helper, and
runtime share this definition. Runtime uses the framework include path and does
not include host headers from `system/key/`. The public-key size is separate
from the runtime/application ABI call contract.

Arduino SDK archives include the P-256 reference private/public keys,
`generate-keys.sh`, `generate-keys.bat`, `system/key/`, `system/crypto/` source
and licenses, the shared framework headers, and `APPLICATION_SIGNING.md`. The Arduino
recipe supplies the SDK key path directly; no separately installed signing
tool is required. Development sketches under `libraries/RTDuo/development/`
remain in the repository and are excluded from SDK packages.

The release workflow packages existing runtime HEX files. Rebuild each runtime
with the public key corresponding to the distributed private key before release.

## License and Provenance

RTBus-owned source is licensed under MPL-2.0; see LICENSE and NOTICE.
Third-party software keeps its own licenses. See THIRD_PARTY_NOTICES.md and
SOURCE_INFO.md for component information, source availability, and firmware
provenance requirements. These documents are included in SDK packages.
