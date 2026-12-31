ASRL: support the DTR, RTS, DCD and RI attributes

## Summary

`compliance.rst` lists `VI_ATTR_ASRL_DTR_STATE`, `VI_ATTR_ASRL_RTS_STATE`, `VI_ATTR_ASRL_DCD_STATE` and `VI_ATTR_ASRL_RI_STATE` as missing, and using them raises `VI_ERROR_NSUP_ATTR`. Some serial adapters and instruments need DTR or RTS in a certain state, for example because they take their power from these lines.

All four can now be read, and DTR and RTS can be set:

```python
inst.set_visa_attribute(ResourceAttribute.asrl_dtr_state, LineState.unasserted)
```

- With RTS/CTS flow control, setting RTS is ignored, since the flow control drives the line.
- Ports without control lines, such as pseudo terminals, report `VI_ERROR_NSUP_ATTR`. Reading CTS or DSR of such a port raised an `OSError` before.

## News fragment

- [x] User-visible changes should add a Towncrier fragment
- [x] For transport- or protocol-specific changes: `newsfragments/asrl/+control-lines.feature.rst`
- [x] Chosen fragment type: `feature`

## Documentation

- [x] Adapted `compliance.rst`: the four attributes are now listed as Full.

## Testing

The new tests use PySerial's `loop://` port, which connects RTS to CTS and DTR to DSR, and a Linux pseudo terminal. I have not tested with a real serial port.

The full test suite passes on Linux (432 passed; the 131 tests that need instruments are skipped), and so does ruff. mypy reports the same two errors as on `main`.

Assisted by Claude Code
