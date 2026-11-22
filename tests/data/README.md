# Captured EX35 fixtures

Owner-supplied October 2026 serial-over-UDP captures. Hex bytes are exact;
console endpoint labels were removed. Each line remains one UDP datagram, except
`loggamera-request-cycle.hex`, which contains one frame per line (also one datagram
in the original). There are no receive timestamps; tests assign synthetic times.

- `loggamera-request-cycle.hex`: first 46-request cycle from the full request capture.
  The full original has eight identical cycles and an initial stray `00`.
- `pump-reply-datagrams.hex`: all 72 original datagrams, 6460 bytes, 46 responses
  while Loggamera was connected. Temperature payload: 10.3 °C outdoor, 22.2 °C
  indoor, 46.9 °C hot water, explicitly confirmed against the pump display.
- `standalone-reply.hex`: 139-byte response to one captured temperature read,
  RS-422/19200/8N1, Loggamera physically unplugged. CRC 05.
- `standalone-split-reply.hex`: subsequent 104 + 35 byte delivery; total 139,
  CRC ab. Both standalone samples have 12.4/22.0/49.6 °C for those channels.
  These samples are transcribed from the owner's conversation, not synthetic.

Opaque serial addresses are retained to preserve CRC validity. No credentials are
known in these samples. The full unchanged console logs, hashes and experimental
history are retained by the parent research repository; these fixtures are
self-contained for standalone integration testing. Secondary temperature names
come from reference mappings; only the three noted channels were display-confirmed.

`november-power-and-counters.hex` contains five complete frames from the
November 3–21, 2026 passive EX35 run, session
`15ccd1a0-32ab-40c8-9249-6f1e8e0ad4b5`. Each was received whole in one
datagram. The lines preserve all frame bytes including CRC. In line order the
zero-based recording indices are 2, 3, 50 (chunk 000001), 23682 (000025) and
293647 (000423). These cover a running compressor, initial input energy,
zero input, concurrent auxiliary heat and final input energy.
The ordered chunk manifest SHA-256 is
`e57c995cd61cef8fc38e81da4a85ca9d15b08f7267a862d9ed6b32fdb704c0fe`.

`november-status.hex` contains five CRC-valid status frames from the same run,
one reassembled frame per line. In order, the source datagram pairs are
40–41 (chunk 000001), 11616–11617 (000013), 12792–12793 (000014),
23424–23425 (000025), and 26400–26401 (000028). They cover all four demand
and activity codes, including a stopping sample with the unrelated high bit set.
