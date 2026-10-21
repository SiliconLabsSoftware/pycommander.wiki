# Console Streams

PyCommander can capture target console output through four iterable Python classes. Import them from `pycommander` to use the installed Commander flavor, or from `pycommander_cli` or `pycommander_gui` to select one explicitly.

| Class | Commander command | Connection | Output |
| --- | --- | --- | --- |
| `SwoConsoleStream` | `swo read` | Debug adapter (Silicon Labs or generic J-Link) | SWO data; optional hexadecimal output |
| `RttConsoleStream` | `rtt connect` | Debug adapter (Silicon Labs or generic J-Link) | SEGGER RTT data |
| `VcomConsoleStream` | `vcom connect` | Silicon Labs adapter with a VCOM port | Serial VCOM data; optional hexadecimal output |
| `VuartConsoleStream` | `vuart connect` | IP address or hostname | VUART data |

These classes capture **output from the target**. `RttConsoleStream`, `VcomConsoleStream`, and `VuartConsoleStream` can send one or more `command` strings when they connect, but they do not accept input after capture starts. For power measurements, use [[AEM-and-Energy-Measurement]].

## Open, read, and close

Use a context manager so the Commander process closes even if you stop reading early:

```python
from pycommander import RttConsoleStream

with RttConsoleStream(serial_number="440055955", endmarker="DONE") as stream:
    for chunk in stream:
        print(chunk, end="", flush=True)
```

Entering the `with` block calls `open()`. Iteration waits for device data and ends when Commander exits (for example, after an end marker or idle timeout). Leaving the block calls `close()`. You can also call `open()` and `close()` yourself; use `try`/`finally` if you may break out of the loop:

```python
stream = RttConsoleStream(serial_number="440055955")
stream.open()
try:
    captured = ""
    for chunk in stream:
        print(chunk, end="", flush=True)
        captured += chunk  # A marker may span two chunks.
        if "READY" in captured:
            break
finally:
    stream.close()
```

Each item is a **string chunk, not necessarily a line**. Chunks can contain several lines, part of a line, or no line ending. Bytes are decoded with Latin-1, so a multi-byte text encoding such as UTF-8 needs decoding in your own application if required. Commander status messages are kept separate from target output. A Commander status line beginning with `ERROR:` raises `RuntimeError` during iteration. Calling `open()` twice without closing, or iterating before opening, also raises `RuntimeError`.

## SWO

```python
from pycommander import SwoConsoleStream

with SwoConsoleStream(serial_number="440055955", swospeed_hz=875000,
                      timeout_s=5, endmarker="DONE") as stream:
    for chunk in stream:
        print(chunk, end="", flush=True)
```

`SwoConsoleStream` accepts `serial_number`, `ip_address`, and `target_device`, plus:

| Option | Meaning |
| --- | --- |
| `swospeed_hz` | SWO speed in Hz; must match the target application. Commander defaults to 875000. |
| `timeout_s` | End capture after this many seconds without SWO data; omitted means no idle timeout. |
| `endmarker` | End capture when this string appears in the SWO stream. |
| `hex_output` | Yield hexadecimal strings; if set, `endmarker` must also be hex-encoded. |
| `noreset` | Do not reset the target on connection. |
| `channel` | ITM channel to read (0–31); defaults to 0. |
| `monitorall` | Monitor all channels for the end marker and timeout; relevant only when either condition is set. |

## RTT

```python
from pycommander import RttConsoleStream

with RttConsoleStream(serial_number="440055955", command="status",
                      timeout_s=5, endmarker="DONE") as stream:
    for chunk in stream:
        print(chunk, end="", flush=True)
```

`RttConsoleStream` accepts `serial_number`, `ip_address`, and `target_device`, plus:

| Option | Meaning |
| --- | --- |
| `timeout_s` | End capture after this many seconds without RTT data; omitted means no idle timeout. |
| `endmarker` | End capture when this string appears in the RTT stream. |
| `blockaddress` | RTT control-block address as an integer, decimal string, or `0x` string; Commander searches automatically if omitted. |
| `readbuffer` / `writebuffer` | RTT buffer index or name to read from / use for startup commands; each defaults to 0. |
| `terminal` | Virtual RTT terminal (0–15); valid only with the Terminal/0 read buffer. |
| `noreset` | Do not reset the target on connection. |
| `lineending` | Append `cr`, `lf`, `crlf`, or `none` to startup commands; defaults to `crlf`. |
| `command` | One string or a list of strings to send immediately after connecting. |

## VCOM

```python
from pycommander import VcomConsoleStream

with VcomConsoleStream(serial_number="440055955", command="status") as stream:
    for chunk in stream:
        print(chunk, end="", flush=True)
```

`VcomConsoleStream` accepts `serial_number` or `ip_address`, plus:

| Option | Meaning |
| --- | --- |
| `hex_output` | Yield hexadecimal strings. |
| `restartinisp` | Restart the target in ISP mode on connection (supported on select SiWx91x boards). |
| `lineending` | Append `cr`, `lf`, `crlf`, or `none` to startup commands; defaults to `crlf` and is ignored with `hex_output=True`. |
| `command` | One string or a list of strings to send immediately after connecting. |

Configure VCOM baud rate and handshake separately with [`Commander.vcom.config`](Reference-Adapter-AEM-VCOM) or [`Adapter.setVcomConfig`](Adapter-Class). `VcomConsoleStream` has no `timeout_s` or `endmarker` constructor option; close it when you have captured enough output.

## VUART

```python
from pycommander import VuartConsoleStream

with VuartConsoleStream(ip_address="192.168.1.100", command="status",
                        timeout_s=5, endmarker="DONE") as stream:
    for chunk in stream:
        print(chunk, end="", flush=True)
```

`VuartConsoleStream` requires a non-empty `ip_address` (an IP address or hostname). It also accepts `timeout_s` (seconds without data), `endmarker` (stop string), `lineending` (`cr`, `lf`, `crlf`, or `none` for startup commands), and `command` (one string or a list of strings sent once after connecting). Omitting `timeout_s` leaves the stream without an idle timeout; the default line ending is `crlf`.

## See also

- [[Python-API-Overview]] — where streams fit in the Python API.
- [[Commander-Class]] — use `runCommand()` for other raw Commander commands.
- [[Error-Handling]] — synchronous command exceptions and stream errors.
