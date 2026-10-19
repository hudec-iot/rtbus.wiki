# Key Generation and Rotation

[Wiki home](Home) · [Upload and Runtime Installation](Upload-and-Runtime-Installation)

RTDuo uses ECDSA P-256/SHA-256. The application is signed with a private key;
runtime verifies it with the public key stored in its dedicated Flash partition.
Generate a key pair once for a project, then reuse it for application builds.
Each build signs the image using the selected key; it does not generate a new
key pair. Signing is deterministic (RFC 6979), so identical signed content and
private key produce the same signature.

## Generate a Key Pair

The following commands are run from the repository or installed SDK root.
Scripts live in `system/secure/` and locate the SDK root from their own path
before compiling `system/tcc/header.c`. No OpenSSL is required.

### Linux and macOS

```sh
./system/secure/generate-keys.sh
```

The script uses `tcc` when available, otherwise `cc`. To select a compiler:

```sh
TCC=/path/to/tcc ./system/secure/generate-keys.sh
```

To store the keys in an application project instead of `system/secure/`:

```sh
./system/secure/generate-keys.sh /path/to/application/keys
```

### Windows

Run from Command Prompt:

```bat
system\secure\generate-keys.bat
```

The script uses Windows PowerShell and searches for TCC in `PATH`, the installed
SDK's tools directory, and the standard Arduino15 RTBus tools directory. For a
portable Arduino installation or another TCC location, set its executable path:

```bat
set "TCC=C:\path\to\portable\packages\rtbus\tools\tcc\0.9.27\tcc.exe"
system\secure\generate-keys.bat "C:\path\to\application\keys"
```

### Generated Files

| Default path | Format and use |
| --- | --- |
| `system/secure/application-p256-private.key` | 64 hexadecimal digits representing the 32-byte private scalar; used to sign applications |
| `system/secure/application-p256-public.pub` | 65 binary SEC1 bytes (`04 || X || Y`); linked as the default public key when compiling runtime |

Without an output-directory argument, the files are written beside the scripts
in `system/secure/`. The default runtime public key is
`system/secure/application-p256-public.pub`.
Existing files are backed up in a new `.key-backup-*` directory before replacement.
Backups are created inside the selected output directory and excluded from local
Arduino staging and release archives. Explicit relative output directories are
resolved against the caller's working directory.
The scripts create files only; they do not build firmware or update the device.
The `.pub` file is binary and should not be edited in a text editor.

The public key retains its `.pub` filename. Moving keys into `system/secure/`
does not change their contents or the public key already installed on a device.

## Select the Application Private Key

SDK builds default to `system/secure/application-p256-private.key`. Every application
build reads the selected private key and signs the header and payload.

For repository builds, use a repository-relative path available in the container:

```sh
make application BOARD_PROFILE=rak4631 RTBUS_SIGNING_KEY=application/keys/application-p256-private.key
```

For Arduino IDE, replace the SDK reference pair, override
`build.application.signing.key` in the installed platform's `platform.local.txt`,
or set `RTBUS_SIGNING_KEY` before starting the IDE. For example, on Windows:

```ini
build.application.signing.key=C:/path/to/application/keys/application-p256-private.key
```

The same private-key selection applies to Arduino **Burn Bootloader**. A nonempty
`RTBUS_SIGNING_KEY` environment variable takes precedence over the build property.

Application output includes the signed BIN/HEX, `runtime-public.pub`, and
`runtime-key.hex`. The exported public key is derived from the same private key
used for signing. Application BIN/HEX does not contain the public key.

### Arduino CLI Output

Compile with the installed RTDuo platform and select the application private key:

```sh
arduino-cli compile \
  --fqbn rtbus:rtduo:RAK4631 \
  --build-property build.application.pack=true \
  --build-property "build.application.signing.key=/absolute/path/application-p256-private.key" \
  ./HelloWorld
```

By default, the packer exports these files to `HelloWorld/build/RAK4631/`:

```text
HelloWorld.ino.signed.bin
HelloWorld.ino.signed.hex
runtime-public.pub
runtime-key.hex
```

`runtime-public.pub` is the raw 65-byte public key. `runtime-key.hex` contains that
key at the board's fixed Flash address for J-Link installation. Compilation does
not update the device or rebuild runtime. Omit the signing-key property to use
the SDK reference key, unless `RTBUS_SIGNING_KEY` overrides it.

## Update the Device After Changing Keys

A newly generated key pair does not change the public key already stored on the
device. Applications signed with the new private key fail verification against
the old public key. Choose either of these J-Link installation paths.

### Arduino IDE: Reuse the SDK Runtime

1. Select the new private key and compile the application.
2. Connect the configured J-Link probe/server.
3. Run **Tools > Burn Bootloader**. The helper loads the SDK's precompiled
   `runtime.hex`, then writes the public key derived from the selected private key
   into the dedicated key partition before starting the device.
4. Upload the application through YMODEM.

No Zephyr build environment is needed. Even when SDK `runtime.hex` contains the
old default public key, the subsequent key write replaces it with the selected
application public key. YMODEM never changes the trusted key.

### Zephyr Build: Package a New Default Public Key

Alternatively, rebuild runtime using the generated `.pub` file:

```sh
make runtime BOARD_PROFILE=rak4631 \
  RTBUS_IMAGE_PUBLIC_KEY_FILE=application/keys/application-p256-public.pub
```

The normal Zephyr build reads only the public key and links it at the
fixed Flash address. It does not read a private key. The resulting image is
`cores/rak4631/firmware/runtime.hex`. Both the build HEX and SDK runtime HEX contain the default key directly;
`runtime-public.pub` and `runtime-key.hex` are application build artifacts.

Flash this combined runtime HEX through J-Link, then upload the application signed
by its matching private key. Arduino **Burn Bootloader** also requires selecting
that same private key: its helper writes the derived public key after loading
the runtime image. `make jlink.download.runtime` directly flashes `runtime.hex`
with its compiled default public key and does not read a private key.

Reflashing `runtime.hex` replaces the key in the reserved partition with that
image's default public key. If the application uses another key, install its
matching `runtime-key.hex` through J-Link afterward, or use Arduino **Burn
Bootloader** with the matching private key selected.

## Expected Behavior

| Device state / action | Result |
| --- | --- |
| Private key unchanged; matching runtime public key installed | Application verification succeeds, including after repeated flashing |
| New private key; device still has old public key | Application is rejected; runtime and DFU remain available |
| J-Link installs the new matching public key | Applications signed by the new private key can run |
| Only YMODEM updates the application | The installed public key remains unchanged |

See the [Application Signing reference](https://github.com/hudec-iot/rtbus/blob/master/zephyr/application-signing.md)
for image formats, raw 65-byte public-key layout, and per-board Flash addresses.
