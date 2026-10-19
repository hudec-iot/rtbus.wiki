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

- `cores/`: Arduino source entry points, linker layouts, and profile-owned Zephyr config.
- `variants/`: Arduino variant headers.
- `libraries/`: Arduino libraries and examples.
- `system/framework/abi/include/`: shared ABI version, slots, events, and data layouts.
- `system/framework/include/`: application API declarations, wrappers, and shared
  definitions, including `runtime_macro.h` for the public-key size.
- `system/make/`: shared build configuration, board selection, Arduino,
  flash, CI, and native GCC rules.
- `system/startup.S`: application entry and ABI call thunks.
- `system/arduino/`: shared Arduino API implementations included by the
  RAK4631 and RAK3172P/T core entry points. RAK4200 retains its existing adapters.
- `system/secure/`: reference private/public keys and key-generation scripts.
- `system/tcc/header.c`: host-side image packer; the SDK TCC compiles the packer
  and its bundled P-256/SHA-256 source in Docker or Arduino IDE.
- `system/tcc/jlink_runtime.c`: host runtime/public-key checks and J-Link helper.
- `system/tcc/key_store/key_store.c`: host-side Intel HEX output and runtime HEX checks,
  shared by the packer and J-Link helper; it is not compiled into runtime.
- `system/tcc/ymodem_upload.c`: application upload tooling.
- `tools/`: host-side container and packaging tools.
- `tools/scripts/Makefile`: release package/index generation invoked by GitHub Actions.
- `system/make/docker.mk`: shared builder image and container execution settings.
- `cores/<profile>/Makefile`: native application container entry point.
- `zephyr/runtime/`: thin Zephyr runtime application.
- `zephyr/modules/rtbus/`: RTBus subsystem implementation.

## Host Tools and Key Assets

Host source and key assets have separate directories:

```text
system/
├── secure/
│   ├── application-p256-private.key
│   ├── application-p256-public.pub
│   ├── generate-keys.sh
│   └── generate-keys.bat
└── tcc/
    ├── header.c
    ├── jlink_runtime.c
    ├── ymodem_upload.c
    ├── key_store/
    │   ├── key_store.c
    │   └── key_store.h
    └── crypto/
```

`system/tcc/key_store/` contains host HEX processing code, not key material.
The actual reference keys and generation entry points live in `system/secure/`.
The move changes file locations only; it does not generate or rotate keys.

| Flow | Entry and source |
| --- | --- |
| Arduino application packing | `platform.txt` compiles `system/tcc/header.c` with SDK TCC, then executes the packer |
| Standalone native application packing | `system/make/core.mk` compiles the same source with `HOST_CC`, defaulting to `cc` |
| Arduino Burn Bootloader | TCC runs `system/tcc/jlink_runtime.c` |
| Arduino application upload/program | TCC runs `system/tcc/ymodem_upload.c` |
| Key generation | Scripts under `system/secure/` compile the packer to derive the public key |

The packer and J-Link helper include `key_store/key_store.c` and the bundled
host signing sources. MCU application/runtime builds use shared framework
headers; these host implementations are not linked into MCU firmware.

## Signing Assets

`RTBUS_KEY_PUBLIC_SIZE` is defined in
`system/framework/include/runtime_macro.h`. The host packer, J-Link helper, and
runtime share this definition. Runtime uses the framework include path and does
not include host headers from `system/tcc/key_store/`. The public-key size is separate
from the runtime/application ABI call contract.

Local staging and release archives include the complete `system/` tree,
including `system/secure/`, `system/tcc/key_store/`, signing sources and licenses,
and framework headers. They also include `APPLICATION_SIGNING.md`. The Arduino
recipe supplies the SDK key path directly; no separately installed signing
tool is required. Development sketches under `libraries/RTDuo/development/`
remain in the repository and are excluded from SDK packages.

Both packaging paths exclude `.key-backup*` directories. Backups created by key
generation therefore remain local rather than being bundled with the current
reference pair. See [Key Generation and Rotation](Key-Generation-and-Rotation)
for current commands and default paths.

The release workflow packages existing runtime HEX files. Rebuild each runtime
with the public key corresponding to the distributed private key before release.

## License and Provenance

RTBus-owned source is licensed under MPL-2.0; see LICENSE and NOTICE.
Third-party software keeps its own licenses. See THIRD_PARTY_NOTICES.md and
SOURCE_INFO.md for component information, source availability, and firmware
provenance requirements. These documents are included in SDK packages.
