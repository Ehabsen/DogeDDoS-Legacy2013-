# DogeDoS (Legacy 2013)

**ARCHIVED PROJECT: FOR EDUCATIONAL AND HISTORICAL PURPOSES ONLY.**

This repository contains a legacy Perl script written in 2013. It was originally designed as a Proof of Concept (PoC) for network stress testing using UDP sockets. It is preserved here as a snapshot of early programming learning and 2013 internet culture.

## Disclaimer

**This code is deprecated and potentially unsafe.**
* Do not use this script against targets you do not own or have explicit permission to test.
* This code contains significant logic errors (detailed below) and should not be used for modern network testing.
* The author assumes no responsibility for misuse.

## Technical Analysis

The script utilizes Perl's `Socket` module to generate UDP traffic. 

### Usage Syntax
```bash
perl dogedos.pl <IP> <PORT> <PACKET_SIZE> <DURATION>

IP: Target IP address.

PORT: Target port (0 for random).

SIZE: Packet size in bytes (0 for random).

DURATION: Time to run in seconds.

Known Bugs (Legacy Code)
As this was written during the learning phase in 2013, it contains specific constraints regarding TCP/IP standards:

Port Overflow: The randomization logic int(rand(1500000)) exceeds the valid port range (0-65535).

MTU Violation: The packet size randomization allows for payloads larger than the maximum UDP packet size (65,535 bytes), which causes EMSGSIZE errors on most kernels.

History
Created: 2013

Language: Perl

Creator: "EDG Doge" era internet culture artifact from the person who traumatized TeknoMW3 by destroying all other servers but our own.
