TCPIP SOCKET: do not hang when the connection is lost

## Summary

If the instrument closes the connection of a `TCPIP::...::SOCKET` resource, for example because it restarts, these calls go wrong:

- `clear()` and `flush()` never return. They read until nothing is left, but a closed socket is always readable and returns empty data. A write to a Prologix TCPIP interface calls `clear()` too.
- `write()` raises a plain `BrokenPipeError` or `ConnectionResetError`.
- If the connection is still open but the instrument has stopped reading, `write()` ignores the timeout and never returns.

The first two now report `VI_ERROR_CONN_LOST` and the last one `VI_ERROR_TMO`.

The timeout for a write is the time without progress and not the time for the whole message. A large transfer to a slow instrument that worked before still works.

#686 does the same for `read()`. The two changes touch different methods.

## News fragment

- [x] User-visible changes should add a Towncrier fragment
- [x] For transport- or protocol-specific changes: `newsfragments/tcpip/socket/+lost-connection.bugfix.rst`
- [x] Chosen fragment type: `bugfix`

## Documentation

`compliance.rst` needs no change, since it doesn't mention these cases.

## Testing

The new tests use a real connection to a local socket that is closed, reset or not read from. Six of the eight fail without the change; the other two check that `clear()` still discards old data and that a write of 5 MB arrives complete.

The full test suite passes on Linux (429 passed; the 131 tests that need instruments are skipped), and so does ruff. mypy reports the same two errors as on `main`. I have not tested with an instrument, and not on Windows or macOS.

Assisted by Claude Code
