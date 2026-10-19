# Runtime Architecture

[Wiki home](Home) · [Project repository](https://github.com/hudec-iot/rtbus)

## Runtime Architecture

The Zephyr runtime app is intentionally thin. RTBus-owned runtime behavior lives
under:

```text
zephyr/modules/rtbus/
```

Important runtime pieces:

- `services/rtbus_runtime.c`: starts the static RTBus runtime thread, calls
  `rtbus_init()`, and runs the `rtbus_process()` loop.
- `services/rtbus_diagnostics.c`: owns the diagnostics task and handles
  `RTBUS_SYS_INIT`.
- `services/native_service/`: loads the native image, installs the ABI table,
  and runs the native application thread.
- `services/rtbus_cli.c`: parses `@RTBUS:` serial CLI commands.
- `services/rtbus_image.c`: stores, validates, and exposes RTBus application
  images.
- `services/rtbus_image_verify.c`: verifies application signatures using PSA
  Crypto and reads the trusted public key from `runtime_key_partition`.
- `rtbus_sections.ld`: places the default public key in the `RTBUS_KEY` memory
  region defined by the board overlay when P-256 verification is enabled.
- `services/rtbus_ymodem.c`: receives application images over YMODEM.

Expected boot flow:

1. Zephyr starts the RTBus runtime thread.
2. RTBus initialization posts `RTBUS_SYS_INIT`.
3. The diagnostics task receives that event and starts `native_service`.
4. The native service creates and runs the native application thread.

## Runtime Configuration

The board overlay defines the public-key partition and `RTBUS_KEY` memory
region. `rtbus_sections.ld` maps `.rtbus_public_key` into that region;
`rtbus_image_verify.c` reads the installed key from Flash for verification.
Host tools under `system/tcc/` use `key_store/` to generate and inspect HEX files
on the computer; they are not part of the runtime firmware. Reference keys and
generation scripts live separately under `system/secure/`. The default runtime
build reads `system/secure/application-p256-public.pub`, while application
packing defaults to the matching private key in that directory.

Common RTBus runtime options are configured through Zephyr Kconfig and profile
`.conf` files:

- `CONFIG_RTBUS_IMAGE_RAM_MAX`: maximum private RAM an RTBus image may declare.
- `CONFIG_RTBUS_IMAGE_FLASH_PENDING_MAX`: RAM buffer used to coalesce image
  writes before flushing to flash. The default is `256`; `rak4631` overrides it
  to `1024`.
- `CONFIG_RTBUS_RUNTIME_THREAD_STACK_SIZE`: RTBus runtime thread stack size.
- `CONFIG_RTBUS_RUNTIME_SERIAL_RX_BUFFER_SIZE`: runtime serial RX buffer size.

Per-profile settings live in:

```text
cores/<profile>/zephyr/runtime.conf
```
