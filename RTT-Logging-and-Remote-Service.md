# RTT Logging and Remote Service

[Wiki home](Home) · [Runtime installation](Upload-and-Runtime-Installation)

## RAK4631: RTT Logger Cannot Find the Control Block over Remote Service

Recorded on 2026-11-04. The affected setup used RAK4631/nRF52840,
Zephyr v4.4.0, WSL2 with Podman, builder image
`ghcr.io/hudec-iot/rtbus-zephyr:1.0.1`, and its bundled J-Link V9.70 tools.
Windows hosted J-Link Remote Service and the physical probe.

### Symptom

The previous `make jlink.rttlog BOARD_PROFILE=rak4631` implementation invoked
`JLinkRTTLoggerExe` inside the container. It connected to the remote probe and
reported its serial number, then exited with status 255:

```text
Searching for RTT Control Block...RTT Control Block not found. Cannot get data.
```

The same failure occurred with an explicit `-RTTAddress 0x20000410`.
This was a failure to establish RTT, rather than an established RTT channel
temporarily containing no log messages.

### Findings and Likely Cause

- The exported build's `.config` enabled `CONFIG_LOG`, `CONFIG_PRINTK`,
  `CONFIG_USE_SEGGER_RTT`, `CONFIG_RTT_CONSOLE`, `CONFIG_LOG_BACKEND_RTT`,
  `CONFIG_LOG_PRINTK`, and the deferred log processing thread. The backend
  used RTT up-channel 0.
- The matching `zephyr.map` placed `_SEGGER_RTT` at `0x20000410`, already
  inside the first 64 KiB of SRAM. Expanding the search range was not
  necessary for that image.
- Windows RTT Viewer read logs successfully at this address through both
  direct access and the same Remote Service. Firmware output, the address,
  and the remote transport were therefore working in these comparisons.
- Replacing the container Logger executable with an explicit Python SDK
  workflow restored log output. This workflow uses the container's existing
  J-Link shared library through the already-installed `pylink-square` package.

Insufficient waiting during RTT initialization/discovery is the leading
hypothesis, potentially exposed by remote connection latency. It is **not a
confirmed root cause**: the replacement also makes connection and initialization
steps explicit, so success does not isolate timeout as the sole difference.
No internal Logger timeout value has been established, and this observation
does not imply that all versions of `JLinkRTTLoggerExe` fail.

The Logger also printed a garbled `Default logfile path` even when invoked
with `-?` without connecting to hardware. Its relationship to the discovery
failure is unknown.

### Current Working Implementation

`system/make/flash.mk` runs `tools/scripts/jlink_rtt.py` using the existing
container and Remote Service configuration:

```text
WSL2 / container / Python J-Link SDK client
    -> Windows J-Link Remote Service
    -> J-Link probe
    -> nRF52840 RTT up-channel 0
```

The script:

1. Opens the remote connection and selects the target, interface and speed.
2. Uses `JLINK_RTT_ADDRESS` when specified; otherwise reads `_SEGGER_RTT` from
   the exported map. If no usable map address is available, it uses the
   configured search ranges.
3. Starts RTT and waits up to 10 seconds for an up-channel to become available,
   checking every 50 ms.
4. Continuously reads up-channel 0 to standard output and reports diagnostics
   to standard error. An empty buffer does not end the session.
5. On discovery timeout, attempts to display the 16-byte control block header
   when an address is known. Ctrl+C stops RTT and closes the connection.

The script does not request a target reset, flash operation or firmware update.
The user confirmed successful log output with this implementation.

### Usage

Keep Windows Remote Service running and stop competing RTT readers/debug
sessions before connecting:

```sh
make jlink.rttlog BOARD_PROFILE=rak4631
```

The default endpoint is `127.0.0.1:19020`, using SWD at 1000 kHz.
Override the endpoint or control block address when needed:

```sh
make jlink.rttlog BOARD_PROFILE=rak4631 JLINK_IP=127.0.0.1:19020 JLINK_RTT_ADDRESS=0x20000410
```

The address is specific to the linked firmware and may move after rebuilding.
Use the map matching the image actually flashed on the board:

```text
cores/rak4631/firmware/build.runtime/zephyr/zephyr.map
```

For an independent Windows comparison, run
`tools/scripts/jlink-rtt-remote.bat` from Windows. It launches RTT Viewer over
TCP/IP through Remote Service, rather than direct USB. Its default address is
the address above; pass a different address if the firmware map changes.

Direct Windows RTT Viewer access failed while Remote Service was running in
the reported setup, and worked after stopping the service. Keep access paths
consistent and use one reader at a time; this does not establish that Remote
Service itself consumes or intercepts RTT data.

### What Did Not Fix This Incident

Adding explicit logging settings and enlarging the RTT search range did not
resolve the failure. Do not change runtime logging, USB initialization or power
management to compensate for this host-tool issue without separate evidence.

SEGGER references: [RTT Logger](https://kb.segger.com/J-Link_RTT_Logger) and
[RTT Viewer](https://kb.segger.com/J-Link_RTT_Viewer).
