# faro

A nose for packets :)

## What?

`faro` is a packet capture and protocol analyzer in Zig, using only the standard
library. It captures from live interfaces and reads and writes pcap and pcapng
files. It dissects Ethernet, VLAN, ARP, IPv4, IPv6, ICMP, TCP, UDP, DNS, DHCP,
TLS, HTTP/1.1, HTTP/2 and QUIC, follows streams, and has a terminal UI with
display filters in the style of Wireshark.

## Why?

Wireshark is the tool everyone reaches for when the network lies. `faro`
rebuilds it for speed: capture at full line rate without dropping a packet, and
dissection fast enough to keep up.

## Hardcore feature

Speed and exactness at the same time:

- Zero-drop capture at 10 Gbit/s with AF_XDP, through its own raw syscalls and
  shared rings, writing pcapng with no copies on the fast path
- TCP stream reassembly that handles retransmissions, overlaps, out-of-order
  segments and lost captures the way Wireshark does
- TLS 1.3 and QUIC decryption from key log files (`SSLKEYLOGFILE`), with its own
  HKDF and AEAD code, then HTTP/2 and HTTP/3 dissection on top
- A display filter language compiled to bytecode

## Verifiable

- On public capture corpora (the Wireshark sample captures and others), the
  fields `faro` dissects match one pinned version of `tshark -T json`, field for
  field, for every protocol `faro` supports.
- With key logs, decrypted TLS 1.3 and QUIC streams match what `tshark` decrypts
  from the same files.
- On a 10 Gbit/s link driven by a traffic generator at line rate, capture drops
  zero packets over 10 minutes, counted at both ends.
- Offline dissection of a large capture runs at 10 Gbit/s or more on one
  machine; live dissection publishes whatever rate it honestly reaches.
- 24 hours of fuzzing every dissector produces no crashes.

## Scope

About 7 weeks: pcap/pcapng and AF_XDP capture; link, network and transport
dissectors; TCP reassembly; TLS and QUIC decryption; HTTP/2 and HTTP/3; filter
language and terminal UI; tshark grading harness.
