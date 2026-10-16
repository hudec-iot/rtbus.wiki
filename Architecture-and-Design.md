# Architecture and Design

[Wiki home](Home) · [Project repository](https://github.com/hudec-iot/rtbus)

## Why RTBus

RTBus was started to make embedded application delivery feel closer to Arduino
while keeping the firmware foundation under Zephyr. The target workflow is:

- keep board bring-up, drivers, transports, storage, update policy, and runtime
  services in one resident firmware image;
- build user code as a small RTDuo native application image;
- expose runtime functionality through a stable RTBus ABI instead of linking
  every application directly against the full firmware;
- update or replace the application image without rebuilding the whole runtime;
- keep the runtime/application boundary understandable for small MCU targets.

This is useful when the product has a stable firmware platform but application
logic changes often: demos, field scripts, customer-specific behavior,
teaching examples, diagnostics, or board validation programs. RTBus gives those
applications a predictable ABI surface and an Arduino-compatible authoring
model, while the runtime continues to own the hardware integration.

## Why Recommend It

RTBus is recommended for projects that want a lightweight embedded application
profile rather than a full dynamic module system. The design favors:

- Arduino-compatible application source and package identity.
- A small, explicit runtime ABI for native applications.
- Per-board profile configuration through `cores/<profile>/profile.mk` and
  Zephyr `.conf` / overlay files.
- Runtime-controlled DFU using `@RTBUS:DFU=APP` and YMODEM.
- Simple image metadata, validation, and launch behavior owned by RTBus.
- A thin Zephyr application with RTBus behavior organized as a Zephyr module.

## RTDuo vs Arduino Core on Zephyr

RTDuo is not a conventional Arduino core that compiles each sketch into a full
Zephyr firmware image. RTDuo keeps a Zephyr/RTBus runtime resident on the
device and builds Arduino-style user code as a smaller native application image
that talks to the runtime through the RTBus ABI.

In a typical Arduino Core on Zephyr model, the Arduino sketch, Arduino core,
Zephyr kernel, drivers, board configuration, and product services are linked
together into one firmware image. Updating the application usually means
rebuilding and replacing that full image.

In RTDuo, the runtime owns the board integration and product services. The
application image is a separate RTBus image with metadata, validation, and a
native application thread managed by `native_service`. This makes the runtime
boundary explicit: application code calls the runtime through ABI functions
instead of linking directly against every Zephyr or driver symbol.

This architecture is useful when the runtime should remain stable while
application behavior changes independently. The tradeoff is that applications
can only use capabilities exposed through the RTBus ABI, and that ABI becomes a
long-term compatibility surface that must be designed and maintained.

## RTBus and Zephyr LLEXT

RTBus is not a replacement for Zephyr LLEXT. They solve related but different
problems.

Zephyr LLEXT is Zephyr's Linkable Loadable Extensions subsystem. It loads
precompiled ELF extensions at runtime, links them with the main Zephyr binary,
and lets the host inspect symbols or call functions from the extension.

RTBus uses a narrower product/application model:

- RTBus applications target the RTBus runtime ABI, not arbitrary Zephyr kernel
  symbols.
- RTBus keeps hardware services, ABI tables, image storage, validation, and
  native application launch under the RTBus runtime.
- RTDuo applications are packaged for the Arduino-compatible
  `rtbus:rtduo:<board>` workflow.
- RTBus image updates are designed around a resident runtime and an application
  slot, currently driven by the RTBus CLI and YMODEM.

Choose LLEXT when you want Zephyr-native loadable ELF extensions that link into
a Zephyr application and use the LLEXT loader/symbol APIs. Choose RTBus when
you want a stable embedded runtime ABI, Arduino-style application builds, and a
clear product runtime that stays resident while small native applications are
updated independently.
