# Measurements

The figures that mark where the project is, each with the page that holds it and **a photograph of the
run** - the console window it came from, captured when the run finished. Every page says how the
number was taken and what it cannot show; read it before quoting a figure.

The vendor publishes figures of its own for these appliances. They were taken another way, with many
connections through the box, and are not comparable to a single stream ending on the appliance's own
host.

## The bench

![Three appliances on one bench, 2026-10-17](https://raw.githubusercontent.com/AbdelmonemAwad/os-xgs-npu/main/docs/images/hardware/bench/three-appliances-2026-10-17.jpg)

A PC with a 10G card, the second XGS 3300 as the router in the middle, the first XGS 3300 behind a 10G
fibre and the XGS 136 behind a gigabit link - [bench-2026-10-17.md](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/measurements/bench-2026-10-17.md).

## The XGS 3300

| what | figure | page |
|---|---|---|
| IPv6 connections in the flow table | **9.24 Gbit/s** one way, **9.27** back, all eighteen directions in hardware | [ipv6-and-queues-2026-10-18](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/measurements/ipv6-and-queues-2026-10-18.md) |
| IPsec, the engines at both ends, MTU 9000 | **7.41 Gbit/s**, one stream | [mtu-2026-10-17](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/measurements/mtu-2026-10-17.md) |
| clear text into its host, MTU 9000 | 7.11 Gbit/s, one stream | [mtu-2026-10-17](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/measurements/mtu-2026-10-17.md) |
| the flow table | **99.6%** of frames in hardware | [xgs3300](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/measurements/xgs3300.md) |
| over TLS through the flow table | 2,391 GiB, not a byte changed | [xgs3300](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/measurements/xgs3300.md) |
| one transmit buffer per slot | loss under load on another port from 29.2% to **0.0%** | [xgs3300](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/measurements/xgs3300.md#the-same-sweep-with-a-buffer-per-instruction-slot) |

![IPv6 through the XGS 3300: 9.24 Gbit/s and 9.27 back, all eighteen directions in hardware](https://raw.githubusercontent.com/AbdelmonemAwad/os-xgs-npu/main/docs/images/measurements/ipv6-and-queues-2026-10-18/xgs3300-ipv6.png)

<table>
<tr>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/AbdelmonemAwad/os-xgs-npu/main/docs/images/measurements/mtu-2026-10-17/mtu9000-old3300-ipsec-in.png" alt="IPsec into the first XGS 3300 at MTU 9000: 7.41 Gbit/s" width="100%"><br><sub>IPsec into the first XGS 3300 at MTU 9000: 7.41 Gbit/s</sub></td>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/AbdelmonemAwad/os-xgs-npu/main/docs/images/measurements/bench-2026-10-17/30-ipsec-hw-pc-to-old3300.png" alt="IPsec in hardware at both ends, MTU 1500: 1.85 Gbit/s" width="100%"><br><sub>IPsec in hardware at both ends, MTU 1500: 1.85 Gbit/s, as in clear text</sub></td>
</tr>
</table>

## The XGS 136

| what | figure | page |
|---|---|---|
| receive, one stream | **773 Mbit/s** in and **934** out - was 18.3 with a ten-millisecond poll | [a hundred polls a second](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/findings/a-hundred-polls-a-second-on-the-armada.md) |
| MTU 9000 through both switch chips | **989 Mbit/s** clear, **982** through the IPsec tunnel | [mtu-2026-10-17](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/measurements/mtu-2026-10-17.md) |
| IPsec in hardware at both ends, MTU 1500 | **902 Mbit/s** in, 893 out | [bench-2026-10-17](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/measurements/bench-2026-10-17.md) |
| four transmit queues | all four in use, **941 Mbit/s**, the link full | [ipv6-and-queues-2026-10-18](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/measurements/ipv6-and-queues-2026-10-18.md#the-xgs-136s-four-transmit-queues) |

<table>
<tr>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/AbdelmonemAwad/os-xgs-npu/main/docs/images/measurements/receive-poll-2026-10-17/10ms-64.png" alt="Before: the ten-millisecond poll" width="100%"><br><sub>Before: polled every ten milliseconds, 64 frames a pass</sub></td>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/AbdelmonemAwad/os-xgs-npu/main/docs/images/measurements/receive-poll-2026-10-17/1ms-1024.png" alt="After: every millisecond, 1,024 frames a pass" width="100%"><br><sub>After: every millisecond, 1,024 frames a pass</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/AbdelmonemAwad/os-xgs-npu/main/docs/images/measurements/bench-2026-10-17/34-ipsec-hw-pc-to-136.png" alt="IPsec in hardware into the XGS 136: 902 Mbit/s" width="100%"><br><sub>IPsec in hardware into the XGS 136: 902 Mbit/s</sub></td>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/AbdelmonemAwad/os-xgs-npu/main/docs/images/measurements/ipv6-and-queues-2026-10-18/xgs136-txq-2026-10-18-four-queues.png" alt="Four transmit queues, all in use" width="100%"><br><sub>Four transmit queues: 937, 941 and 941 Mbit/s, eight streams spread over all four</sub></td>
</tr>
</table>

## An owner's XGS 87

There is no XGS 87 in the lab. [killahop](https://github.com/killahop) ran these on killahop's own and
posted the readings in the issues - console text, so no photograph here - and the project keeps them,
under killahop's copyright and CC BY 4.0, in
[xgs87-killahop](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/measurements/xgs87-killahop/README.md).

| what | figure | page |
|---|---|---|
| the eMMC under FreeBSD | with FreeBSD's own driver the card did not come up; with fchemmc **50 MHz, 4 bits**, no error | [emmc](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/measurements/xgs87-killahop/emmc.md) |
| the system on the eMMC | installed, started from it and taken through a kernel update on **2026-11-23**; its system disk since, by killahop's report of 2026-12-14 | [xgs87-killahop](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/measurements/xgs87-killahop/README.md#the-emmc-from-a-fault-to-the-system-disk) |
| the eMMC's wear | **10 to 20 %** of its estimated life used, the same before OPNsense ran on it and on 2026-12-11 | [ext-csd](https://github.com/AbdelmonemAwad/os-xgs-npu/blob/main/docs/measurements/xgs87-killahop/ext-csd.md) |

## Every run

- [docs/measurements/](https://github.com/AbdelmonemAwad/os-xgs-npu/tree/main/docs/measurements) - every page of measurements
- [docs/images/measurements/mtu-2026-10-17/](https://github.com/AbdelmonemAwad/os-xgs-npu/tree/main/docs/images/measurements/mtu-2026-10-17) - every window of the MTU series, from 576 to 9000, on both appliances
- [docs/images/measurements/bench-2026-10-17/](https://github.com/AbdelmonemAwad/os-xgs-npu/tree/main/docs/images/measurements/bench-2026-10-17) - the bench's clear text and IPsec runs

---

[Home](Home) &middot; [Photographs](Photographs) &middot; [Timeline](Timeline)
