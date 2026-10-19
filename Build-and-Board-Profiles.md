# Build and Board Profiles

[Wiki home](Home) · [Project repository](https://github.com/hudec-iot/rtbus)

For editor setup and extension recommendations, see
[Zephyr Development with VS Code](Zephyr-Development-with-VS-Code).

## Board Profiles

The build is selected with `BOARD_PROFILE=<profile>`. Current active profiles
are defined by `system/make/boards.mk`:

- `rak4631`
- `rak3172p`
- `rak3172t`
- `rak4200`

Each profile owns its board mapping in `cores/<profile>/profile.mk`, and its
runtime Zephyr settings under `cores/<profile>/zephyr/`.

Useful inspection command:

```sh
make board.profile BOARD_PROFILE=rak4631
```

## Build

Builds use `ghcr.io/hudec-iot/rtbus-zephyr:1.0.1` through Docker or Podman.
The image is pulled automatically when it is not available locally.

The Dockerfile remains in `tools/docker/` for image maintenance. Publication
uses the existing GitHub Actions flow: manually run `.github-tri_packages.yml`
in `hudec-iot/rtbus-internal` with `image_tag` and `public_ref`. It dispatches
`.github-ci_packages.yml` in `hudec-iot/rtbus`, which builds the image through
`make -C tools/docker build`, authenticates with its `GITHUB_TOKEN`, and pushes
the image directly to GHCR. GitHub Actions owns login and publication;
`tools/docker/Makefile` only builds the image.

To rebuild the image locally from the repository root:

```sh
make -C tools/docker build
```

List Arduino boards exposed by the local package:

```sh
make arduino.boards
```

Build the default Project development sketch at
`libraries/RTDuo/development/Project/` (retained in the repository and excluded
from Arduino SDK packages):

```sh
make application BOARD_PROFILE=rak4631
```

Build the simple HelloWorld sketch instead:

```sh
make application \
  BOARD_PROFILE=rak4631 \
  ARDUINO_SKETCH=libraries/RTDuo/examples/HelloWorld
```

Build the directly bootable Zephyr runtime:

```sh
make runtime BOARD_PROFILE=rak4631
```

Build a standalone native C application from its core directory:

```sh
cd cores/rak4631
make
```

The board-local Makefile starts the builder container and invokes
`system/make/core.mk` inside it. Zephyr GCC and the image packer run in the
container; no host Zephyr SDK installation is required. Native artifacts are
written to `cores/<profile>/build/`. Run `make clean` in the same core directory
to remove them.

`VM` selects Docker or Podman, and `DOCKER_IMAGE` overrides the published
image at either the root or board-local build entry. To try Dockerfile changes
locally before publishing:

```sh
make -C tools/docker build RTBUS_BUILDER_IMAGE=localhost/rtbus-zephyr:dev
make application BOARD_PROFILE=rak4631 DOCKER_IMAGE=localhost/rtbus-zephyr:dev
```

The root `make application` and `make application.clean` commands always use
the Arduino flow. Native builds use `cores/<profile>/Makefile`; there is no
root GCC backend selector.

`arduino-cli.yaml` configures the repository-local Arduino data, downloads,
and package directories used by the root Arduino commands.

Runtime builds are exported under `cores/<profile>/firmware/build.runtime/`.
Successful builds copy `zephyr/zephyr.hex` to
`cores/<profile>/firmware/runtime.hex` for SDK distribution and J-Link flashing.
The runtime boots directly from Flash offset zero; MCUboot, its image header,
secondary image slot and scratch partition are no longer used.

## Flash Layout

Default signing assets live under `system/secure/`: application packing uses
`application-p256-private.key`, and runtime compilation uses
`application-p256-public.pub`. Override `RTBUS_SIGNING_KEY` or
`RTBUS_IMAGE_PUBLIC_KEY_FILE` to select another pair. Key-generation commands
and replacement procedures are documented in
[Key Generation and Rotation](Key-Generation-and-Rotation).

Flash offsets are relative to the MCU Flash base (`0x00000000` on RAK4631,
`0x08000000` on the STM32 profiles):

| Profile | Runtime offset / size | Public-key offset / size | Application offset / size | Settings offset / size |
|---|---|---|---|---|
| RAK4631 | `0x00000 / 0xEB000` | `0xEB000 / 0x1000` | `0xEC000 / 0xA000` | `0xF8000 / 0x8000` |
| RAK3172P/T | `0x00000 / 0x30800` | `0x30800 / 0x800` | `0x31000 / 0xA000` | `0x3B000 / 0x5000` |
| RAK4200 | `0x00000 / 0x17800` | `0x17800 / 0x800` | `0x18000 / 0x4000` | `0x1C000 / 0x4000` |

The public-key partition stores a raw 65-byte SEC1 P-256 public key. The normal
Zephyr build links the default public key into this region, so `runtime.hex`
contains both runtime code and its default key. Application YMODEM updates do
not write this partition.

RAK4631 leaves the former 8 KiB scratch region at `0xF6000` unallocated.
Application and settings addresses are preserved. Application `.signed.bin`
and `.signed.hex` are RTBus-header-packed images, independent of MCUboot;
they retain their required native image header.

Rebuild runtime before flashing or releasing this layout. An old MCUboot
runtime cannot be made directly bootable just by renaming its HEX file.
Arduino staging and release archives exclude legacy `bootloader.hex` and
`runtime.signed.hex`; package creation does not build new firmware.
Cleaning runtime build output preserves the new SDK image.

Generated Arduino and Zephyr build outputs are ignored by git.

See [Application Signing](https://github.com/hudec-iot/rtbus/blob/master/zephyr/application-signing.md) for the P-256 image format and reference-key configuration.
