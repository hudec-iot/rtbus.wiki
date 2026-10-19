# Zephyr Development with VS Code

[Wiki home](Home) · [Build and Board Profiles](Build-and-Board-Profiles)

This guide describes the current VS Code entry points for RTBus Zephyr runtime
development. Full environment installation guidance will be implemented later.

## Workspace Files

Open the repository root in VS Code. Editor settings, extension recommendations,
and the RTDuo extension source are grouped under `.vscode/`:

```text
.vscode/
├── settings.json
├── extensions.json
└── extensions/
    └── rtduo-platform/
        ├── package.json
        └── extension.js
```

`settings.json` excludes `.arduino/` and `.west/` from Explorer, search, and file
watching. The directories remain available to build tools.

## Extension Recommendations and Setup

`extensions.json` recommends `rtbus.rtduo-platform`, matching the publisher and
name in the extension manifest. VS Code uses this file for workspace extension
recommendations; users choose whether to install the recommended extension.

Installing through the recommendation requires a Marketplace release under
that ID. The recommendation is configured, but Marketplace availability has
not been confirmed. Keeping extension source under `.vscode/extensions/` does
not automatically install or activate it. A local VSIX installation is a
separate distribution option, not something `extensions.json` performs.

The intended onboarding flow is:

1. VS Code offers the workspace extension recommendation.
2. The user installs the RTDuo extension once it is available.
3. The installed extension checks the development environment and provides
   setup guidance.

The third step currently provides only the command-time checks described
below. A complete installation wizard is deferred. `extensions.json` does not
install Docker, Podman, make, SDKs, or container images.

## Current Extension Commands

After installing or launching the extension in an extension development host,
the available commands are:

- `RTDuo: Compile Arduino Example`: selects a board and invokes the root
  `make application` target. This builds an application, not the Zephyr runtime.
- `RTDuo: Open Builder Shell`: opens a shell in the builder container with the
  repository mounted at `/workdir`.

These commands look for Docker or Podman. If neither is found, they report an
error asking the user to install a container CLI or configure `DOCKER_EXE`.
They pull the extension's configured builder image when it is missing.
Activation itself currently opens the RTDuo output channel; it does not run a
full environment check or installation wizard. Host tools must be installed
separately for now.

The extension currently pins `ghcr.io/hudec-iot/rtbus-zephyr:1.0.0`. Its image
selection should be reviewed against the build configuration when completing
the setup workflow; the extension and Makefile defaults are separate settings.

## Runtime Development

Use the existing root target to build the Zephyr runtime, for example:

```sh
make runtime BOARD_PROFILE=rak4631
```

Builds run through the builder container; a host Zephyr SDK is not required for
this flow. The current extension has no dedicated runtime build command.
See [Build and Board Profiles](Build-and-Board-Profiles) for container selection,
other board profiles, and artifact paths.

Board-specific runtime configuration belongs in
`cores/<profile>/zephyr/runtime.conf` and `runtime.overlay`. RTBus services belong
under `zephyr/modules/rtbus/`; keep `zephyr/runtime/src/main.c` minimal.
See [Runtime Architecture](Runtime-Architecture) for subsystem ownership and
the boot sequence.

## Deferred Work

- Package and distribute the RTDuo extension so the recommendation can lead to
  an installable extension.
- Implement environment checks and installation guidance for required host tools.
- Align builder image selection and board choices with the active build profiles.
- Add a dedicated runtime build command if needed.

This page documents the current configuration and planned onboarding. It does
not claim that the complete installation flow has been implemented or verified.
