# RTBus Documentation

RTDuo builds Arduino-compatible native applications for a resident Zephyr/RTBus
runtime. Applications use the RTBus ABI and can be updated independently of the
runtime firmware.

Start with the [project README](https://github.com/hudec-iot/rtbus#readme) for
Arduino IDE installation and the common build commands.

## Guides

| Guide | Contents |
| --- | --- |
| [Architecture and Design](Architecture-and-Design) | Why RTBus, runtime/application boundaries, Arduino Core on Zephyr and LLEXT comparisons |
| [Build and Board Profiles](Build-and-Board-Profiles) | Board selection, Arduino/native builds, containers, artifacts and Flash layouts |
| [Zephyr Development with VS Code](Zephyr-Development-with-VS-Code) | Workspace settings, extension recommendations, current commands and deferred environment setup |
| [Runtime Architecture](Runtime-Architecture) | RTBus subsystem ownership, boot sequence and runtime configuration |
| [RTT Logging and Remote Service](RTT-Logging-and-Remote-Service) | RAK4631 RTT discovery failure, investigation and the working Python SDK reader |
| [Upload and Runtime Installation](Upload-and-Runtime-Installation) | Application updates, J-Link runtime installation, Windows setup and CLI |
| [Key Generation and Rotation](Key-Generation-and-Rotation) | Generate P-256 keys, select application keys, and install matching runtime public keys |
| [Packaging and Repository Layout](Packaging-and-Repository-Layout) | Release workflow, package index, shared Arduino core, TCC tools, secure assets and provenance |

## Reference

- [Application Signing](https://github.com/hudec-iot/rtbus/blob/master/zephyr/application-signing.md)
- [Source Repository](https://github.com/hudec-iot/rtbus)
- [Arduino Package Releases](https://github.com/hudec-iot/rtbus/releases)
