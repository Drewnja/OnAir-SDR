# Zigbee sub-GHz and Thread (3.7)

Both use the same receive-only 802.15.4 receiver (core/src/zigbee). Nothing is sent, joined or answered, no key is asked for or recovered.

## Zigbee, sub-GHz (new)
- 868.3 MHz (Europe, channel 0): BPSK, 300 kchip/s, 20 kbit/s. 906 - 924 MHz in 2 MHz steps (US, Australia, channels 1 - 10): BPSK, 600 kchip/s, 40 kbit/s.
- Chosen by the tuned frequency (below 1 GHz). The Zigbee channel list has the 868 / 915 channels below the 2.4 GHz ones; scan steps through the band you are on.
- PHY: differential encoding, 15-chip PN spreading, raised-cosine chips, preamble 32 zero bits, SFD 0xA7, PHR, PSDU with the FCS. Detection uses the chip-to-chip phase change, so carrier offsets of tens of kHz (+-40 ppm at 868 / 915 MHz) do not matter; the offset is then removed and bits are compared with the bit before.
- Needs: HackRF class radio at 4 Msps (the mode's rate); the demodulator itself works from 2 Msps (868) and 2.4 Msps (915), an RTL-SDR path is not enabled.
- Verified: synthetic loopback only (offsets +-30 / 36 kHz, chip clock +-40 ppm, 8 - 10 dB SNR, 2.4 / 4 / 5 Msps, wrong FCS, noise only). NOT verified: a real 868 / 915 MHz Zigbee transmission.
- Not covered: the 779 MHz (China) and 950 MHz (Japan) PHYs, 2003-style O-QPSK at 915 MHz.

## Thread (new, family 244)
- 2.4 GHz channels 11 - 26, O-QPSK 250 kbit/s (the Zigbee PHY), receive only.
- Shown in the clear: Thread beacons (network name, extended PAN ID, version), MAC headers, devices by 802.15.4 address, MAC commands, frames sent without link security (MLE Discovery Request / Response, the Joiner scan), their 6LoWPAN headers (mesh, fragments, IPHC with inline addresses, UDP ports) and the MLE command / CoAP code.
- Encrypted: almost all Thread traffic is AES-CCM at the link layer. Those frames show the 802.15.4 header, the frame counter and key index and are marked encrypted; the IPv6 / MLE / CoAP content is NOT readable without the network key. OnAir SDR does not decrypt it and does not ask for or recover keys.
- Verified: byte-by-byte frame tests (tests/thread/test_thread_proto.cpp), synthetic O-QPSK loopback with +-100 kHz offset, chip clock error, 10 dB SNR, 4 / 5 Msps, Zigbee mode not calling Thread frames Thread. NOT verified: a real Thread network.

## Zigbee NWK decryption and key recovery (added)
- A Zigbee network key the user imports (Tools > Voice keys, protocol Zigbee) decrypts the NWK payload (AES-CCM*, spec 4.3) and the APS header beneath it. See `decryptNwk` in `core/src/zigbee/zigbee_proto.cpp`.
- **Key recovery from a join.** When a device joins, the coordinator sends the network key in an APS Transport-Key command protected by the key-transport key (derived from the trust-centre link key with the Zigbee keyed hash, spec B.1.4 / B.6). OnAir tries the well-known `ZigBeeAlliance09` link key and every 16-byte Zigbee key the user imported, recovers the network key with `recoverNetworkKey`, keeps it in memory for the session and decrypts that network's traffic from then on. Capture the join (re-pair the device) to obtain the key. Nothing is transmitted and no key is requested from any device.
- Gated behind the Voice-keys first-use notice (`KeyStore::legalAccepted`); the recovered key bytes are never written to the log.
- Crypto helpers: `aesMmoHash`, `zigbeeKeyedHash` in `core/src/voicekeys/net_crypto.cpp` (the AES-MMO hash is known-answer tested; the Transport-Key path has an end-to-end test in `tests/zigbee/test_zigbee_proto.cpp`).

## Not done
- APS-application-layer encryption with a link key (some clusters), the ZLL / Touchlink key exchange (inter-PAN, AES-ECB with the ZLL master key), and a Thread master key: not implemented.
- Tested on synthetic frames and known-answer vectors only; a real over-the-air join has not been decoded yet (needs a user test).
- Z-Wave is another worker's mode (feat37-modesB).
