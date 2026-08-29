Rev2.0

## 1. Overview

CDoC is the mapping specification for carrying CDBUS frames over the CAN / CAN FD bus; any upper-layer protocol on top of CDBUS can be carried over CDoC.  
This document uses CDNET L0 as the example: the address fields of the CDNET frame header are mapped into the 29-bit extended CAN ID, and the ports together with the data that follows are placed in the CAN data field (when not fragmented, the source port is also mapped into the ID); see chapter 2 for details.  
All function port definitions are identical to CDNET; please refer to the CDNET protocol document for them.


Main characteristics of CDoC:

- Supports both CAN 2.0 and CAN FD;
- Uses extended data frames only (29-bit ID); remote frames are ignored;
- Optional fragmentation: packets that do not fit in a single frame can be split across multiple frames.

In all examples of this document, the master address is `00` and the device address is `fe`.


## 2. Mapping from CDNET to CDoC

The correspondence between a CDNET serial frame and a CDoC frame is shown below (FRAG = 0, not fragmented):

<img width="748" height="227" alt="_can_map" src="https://github.com/user-attachments/assets/c820e003-5898-4a26-a0ce-7468974446aa" />

- SRC_MAC and DST_MAC are mapped to bit[27:12] of the CAN ID;
- SRC_PORT is mapped to bit[11:4] of the CAN ID;
- DST_PORT and the following PAYLOAD are placed as-is in the CAN data field;
- The LEN field is dropped: the data length is determined by the CAN DLC together with PAD_LEN;
- The CRC field is dropped: the CAN bus provides its own CRC;
- FRAG is always 0 when not fragmented;
- PAD_LEN is always 0 on CAN 2.0 (as opposed to CAN FD), and the data field then has no PADDING.

The mapping for fragmented transfer (FRAG = 1) is shown below: the SRC_PORT position in the ID is replaced by the fragment status byte FRAG_ST, and the CAN data field carries one slice of the complete CDBUS payload starting from SRC_PORT; only the last fragment carries PADDING, see chapter 3.

<img width="748" height="295" alt="_can_map_frag" src="https://github.com/user-attachments/assets/81463a0d-0eff-4560-bc63-1707ffb6619a" />

The reply rules are the same as CDNET: source and destination addresses are swapped, and source and destination ports are swapped.


### 2.1 CAN ID Definition

The 29-bit ID is divided, in order, into 5 fields: `[1-bit, 8-bit, 8-bit, 8-bit, 4-bit]`:

- **FRAG**: bit[28], fragmented transfer: 0 = not fragmented, 1 = fragmented.
- **SRC_MAC**: bit[27:20], the CDNET source address, same as the field of that name in the serial frame.
- **DST_MAC**: bit[19:12], the CDNET destination address; `ff` is the broadcast address.
- **SRC_PORT / FRAG_ST**: bit[11:4], its meaning depends on the FRAG bit:
  - FRAG = 0 (not fragmented): this field is the CDNET source port, i.e. the first byte of the CDBUS payload;
  - FRAG = 1 (fragmented): this field is the fragment status byte FRAG_ST, see the next chapter.
- **PAD_LEN**: bit[3:0], number of padding bytes at the end of the data field. Always 0 for CAN 2.0. The CAN FD data length can only be 0 ~ 8, 12, 16, 20, 24, 32, 48 or 64 bytes; when the effective data length is not one of these values, the data is padded with zeros up to the next valid length, and PAD_LEN tells the receiver how many trailing bytes to discard.


### 2.2 Data Field

The content of the CAN data field depends on the FRAG bit:

- FRAG = 0 (not fragmented): the data field is the CDBUS payload without its first byte (SRC_PORT), i.e. DST_PORT + port data, followed by PAD_LEN bytes of PADDING (if any);
- FRAG = 1 (fragmented): the data field is one slice of the complete CDBUS payload (SRC_PORT + DST_PORT + port data) split across frames; only the last fragment carries PADDING, see chapter 3.

A non-fragmented frame can therefore carry at most 7 bytes (CAN 2.0) or 63 bytes (CAN FD) of port data; larger packets must use fragmented transfer.


### 2.3 Example: Read Register

Take the read-register command as an example (function port 05, read 4 bytes at address 0x0124). The CDNET serial frame is `00 fe 06 40 05 00 24 01 04 [CRC]`; mapped to CDoC it becomes (M = Master, S = Slave; the 5 CAN ID fields are to the left of the vertical bar, the CAN data field to the right). Since all ID fields are nibble-aligned, writing the ID as an 8-digit hex number exposes the fields directly, e.g. `0x000fe400` reads as FRAG = 0, SRC_MAC = 00, DST_MAC = fe, SRC_PORT = 40, PAD_LEN = 0:

<img width="748" height="151" alt="_eg_read" src="https://github.com/user-attachments/assets/29c2621b-7b09-4f29-9020-3d35549d61db" />

- $\color{#f5b041}{①}$ : FRAG = 0, not fragmented
- $\color{#58d68d}{②}$ : Source address `00` (master)
- $\color{#58d68d}{③}$ : Destination address `fe` (device)
- $\color{#5dade2}{④}$ : Source port, temporary port `40`
- $\color{#f5b041}{⑤}$ : PAD_LEN = 0, no padding
- $\color{#5dade2}{⑥}$ : Destination port, function port `05` (register access)
- $\color{#af7ac5}{⑦}$ : Port data: sub-command read, register address 0x0124, length 4
- $\color{#af7ac5}{⑧}$ : Reply status code, 0 means no error
- $\color{#af7ac5}{⑨}$ : Returned register data 0x01020304

In the reply, addresses and ports are swapped: the ID carries source address `fe`, destination address `00` and source port `05` (function port); the first byte of the data field is the destination port `40`.


### 2.4 Example: CAN FD Padding

Read address 0x0124 again, but 8 bytes at once. The reply data field is `40 00` plus 8 bytes of register data, 10 bytes in total, which must be padded to 12 bytes on CAN FD:

<img width="748" height="151" alt="_eg_canfd" src="https://github.com/user-attachments/assets/af54ec95-3b66-4b14-b54e-ee25998a4ee0" />

- $\color{#af7ac5}{①}$ : Read length 8
- $\color{#f5b041}{②}$ : PAD_LEN = 2, indicating 2 bytes of trailing padding
- $\color{#af7ac5}{③}$ : The 8 bytes of returned register data
- $\color{#f5b041}{④}$ : 2 bytes of padding, to be discarded by the receiver

On CAN 2.0 this reply does not fit in a single frame and must be fragmented; see the example in the next chapter.


## 3. Fragmented Transfer

When the CDBUS payload (including SRC_PORT and DST_PORT) exceeds the capacity of a single frame, i.e. when the CDNET LEN is greater than 9 (CAN 2.0) or 65 (CAN FD), it can be split across multiple frames. Fragmentation is optional; devices without fragmentation support can only exchange packets that fit in a single frame.

In a fragmented transfer the FRAG bit is set to 1 and the SRC_PORT position in the ID is replaced by the fragment status byte FRAG_ST. The CAN data field carries the complete CDBUS payload starting from SRC_PORT, split into chunks of at most 8 bytes (CAN 2.0) or 64 bytes (CAN FD) per frame; only the last frame may carry padding:

<img width="748" height="242" alt="_can_frag" src="https://github.com/user-attachments/assets/57e3c2e8-5429-40ed-9014-ce168006e26e" />

All fragments of one packet share the same SRC_MAC and DST_MAC; the receiver uses them to tell fragments from different senders apart.


### 3.1 Fragment Status Byte FRAG_ST

<img width="748" height="98" alt="_frag_st" src="https://github.com/user-attachments/assets/74af5979-3084-4000-a1e8-a7910f3a7f38" />

- bit[7:6]: reserved, fixed to 0
- bit[5:4] TYPE: fragment type
  - 00: first fragment
  - 01: middle fragment
  - 10: last fragment
  - 11: abort the transfer (optional support)
- bit[3:0] CNT: incrementing counter, +1 per fragment (modulo 16); the first fragment need not start from 0

If the receiver detects a CNT discontinuity, a packet that is too large, or is temporarily unable to receive, it simply drops the packet without replying; recovery is left to the upper layer (e.g. timeout and retry). Read nibble-wise, the high digit of FRAG_ST is the fragment type and the low digit the counter, e.g. `00 11 12 23` means first, middle (CNT 1, 2), last (CNT 3).


### 3.2 Example: CAN 2.0 Fragmentation

Continuing the 8-byte register read from the previous chapter, on CAN 2.0 the reply's CDBUS payload is 11 bytes and has to be split into two frames of 8 + 3 bytes:

```
05 40 00 08 07 06 05 04 03 02 01
```

<img width="748" height="212" alt="_eg_frag" src="https://github.com/user-attachments/assets/87f03f7f-ab44-4f0e-a893-5fb03320a918" />

- $\color{#f5b041}{①}$ : FRAG = 1, fragmented transfer
- $\color{#f5b041}{②}$ : First fragment, FRAG_ST = `00`: type = first, CNT = 0
- $\color{#5dade2}{③}$ : In fragmented mode the data field starts at SRC_PORT: source port `05`, destination port `40`
- $\color{#f5b041}{④}$ : Last fragment, FRAG_ST = `21`: type = last, CNT incremented to 1
- $\color{#f5b041}{⑤}$ : PAD_LEN is always 0 on CAN 2.0
- $\color{#af7ac5}{⑥}$ : The remaining 3 bytes of data

After concatenating the data fields of both frames, the receiver obtains the same payload as the CDNET serial frame, with LEN = 11.
