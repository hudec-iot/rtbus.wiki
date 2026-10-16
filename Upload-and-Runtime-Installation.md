# Upload and Runtime Installation

For new keys and public-key updates, see [Key Generation and Rotation](Key-Generation-and-Rotation).

[Wiki home](Home) · [Project repository](https://github.com/hudec-iot/rtbus)

## Application Updates

The Arduino programmer menu contains **YMODEM Application Upgrade**. Normal
uploads and programmer uploads send the signed application image over YMODEM.
The runtime must already be installed and expose the selected serial port.

## Runtime Installation with J-Link

Arduino IDE's **Tools > Burn Bootloader** uses the locally installed J-Link
client to connect to `127.0.0.1:19020` over SWD at 1000 kHz. Select the RTDuo
board; the programmer menu contains only **YMODEM Application Upgrade** for
application updates. Burn Bootloader selects J-Link through the board settings.
The operation loads `cores/<profile>/firmware/runtime.hex`, then writes the
public key derived from the selected application private key into the dedicated
key partition before resetting and starting the board. It does not rebuild
runtime. Select the same private key used to compile the application.
The IDE menu still says Burn Bootloader, but installs the directly bootable runtime. The IDE erase phase only
checks the files; it does not erase the entire chip. RAK4200 needs its firmware
images supplied before this operation can be used. RAK11720 has no runtime
flashing tool configured; its former VS Code action has been removed.

To override the remote server, add `tools.jlink.server=<address>:<port>` to
`platform.local.txt` beside the installed `platform.txt`.

Windows J-Link is installed manually using SEGGER's official installer.
It is not downloaded or unpacked by Boards Manager and is not a package
index dependency. The Windows flashing helper queries `InstallPath` under
`Software\SEGGER\J-Link` in the Windows registry, including version subkeys,
current-user and machine installations, and both 32-bit and 64-bit views.
It executes the registered installation's `JLink.exe` directly on Windows.
No fixed installation version, Docker, Podman or WSL is required by the IDE
flashing operation. If no usable registered installation is found, it reports
that SEGGER's J-Link Software and Documentation Pack must be installed.

The Windows client connects to the remote server over IP. USB driver setup
belongs to the server host that has the physical probe attached. Container
use continues to use `/opt/segger/jlink/JLinkExe` from the builder image.

The repository target `make jlink.download.runtime BOARD_PROFILE=rak4631`
directly flashes `runtime.hex` with its compiled default public key. It does not
read a private key or automatically write the application's `runtime-key.hex`.

## Runtime CLI

The runtime serial CLI accepts lines prefixed with:

```text
@RTBUS:
```

Current commands:

```text
@RTBUS:TEST
@RTBUS:DFU=APP
@RTBUS:REBOOT
```

`@RTBUS:DFU=APP` stops the native service for upgrade handoff, suppresses native
console output, receives `application.signed.bin` by YMODEM on runtime serial
port 0, stores and validates the image, then resumes the native service.

`@RTBUS:REBOOT` requests a cold Zephyr reboot.

The runtime validates P-256 signatures before committing updates and before
loading an application. A rejected application does not disable the runtime CLI;
a correctly signed image can restore operation through `@RTBUS:DFU=APP`.
