Different devices - such as stepper motors, brushless motors, and vibratory bowl controllers - may use different protocols depending on their application. However, the underlying message format remains consistent.

Two basic protocols recommended for all device types are: `Device Info Query` and `Register Read/Write`.

This document focuses on these two functions to introduce the details of the CDNET protocol.

Only Level 0 of the protocol is demonstrated here. Level 0 is sufficient for most common use cases.

## Info String Query

The CDNET protocol is an upper-layer protocol built on CDBUS. CDNET packets are carried within CDBUS data frames.  
For example, here is a full command to query the device's info string:

$\texttt{TX:}$
$\texttt{\color{#58d68d}{00 fe 02} \{ }
\color{#5dade2}{40 01} \{ }
\color{#58d68d}{44 28}}$

<!-- p style="font-family:monospace;">
<span style="color:#58d68d;">00 fe 02</span>&nbsp;
<span style="color:#5dade2;">40 01</span>&nbsp;
<span style="color:#58d68d;">44 28</span>
</p -->


The first 3 bytes ($\texttt{\color{#58d68d}{00 fe 02}}$) and the last 2 bytes ($\texttt{\color{#58d68d}{44 28}}$) are part of the CDBUS frame:
 - $\texttt{\color{#58d68d}{00}}$ = host address (default)
 - $\texttt{\color{#58d68d}{fe}}$ = device address (default, configurable; broadcast address is ff)
 - $\texttt{\color{#58d68d}{02}}$ = data length
 - $\texttt{\color{#58d68d}{44 28}}$ = CRC checksum (MODBUS CRC)

The CDNET L0 packet is $\texttt{\color{#5dade2}{40 01}}$, with:
 - $\texttt{\color{#5dade2}{40}}$ = source port (for CDNET Level 0, bit 7 is always 0)
 - $\texttt{\color{#5dade2}{01}}$ = destination port (command ID) (bit 7 is reserved as 0)

This command has no user data. It simply asks port 01 (Info Query command) for a response.  
The source port 0x40 can be any value and is often treated as a command sequence ID. Using values ≥ 0x40 is recommended.

The device replies with:

$\texttt{RX:}$  
$\texttt{\color{#58d68d}{fe 00 3e} \{ }
\color{#5dade2}{01 40} \{ } \color{#af7ac5}{4d 3a 20 63 64 73 74 65 70}}$  
$\texttt{\color{#af7ac5}{3b 20 53 3a 20 36 66 30 30 38 39 30 30 30 33 35}}$  
$\texttt{\color{#af7ac5}{30 35 32 33 32 35 30 33 33 33 34 32 30 3b 20 53}}$  
$\texttt{\color{#af7ac5}{57 3a 20 76 35 2e 31 2d 31 35 2d 67 62 37 30 36}}$  
$\texttt{\color{#af7ac5}{32 35 38} \{ } \color{#58d68d}{e3 b6}}$

Decoded, this is the ASCII string:  
```
M: cdstep; S: 6f0089000350523250333420; SW: v5.1-15-gb706258
```

Where:
 - M = model
 - S = serial number
 - SW = software version (git-generated: 15 commits after tag v5.1, commit hash b706258)

The hexadecimal representation of the string is:  
$\texttt{\color{#af7ac5}{4d 3a 20 63 64 ... 35 38}}$.

In bootloader mode, `(bl)` is added to the model name for the host to recognize the mode.

Note: the source and destination addresses (CDBUS) and ports (CDNET) are swapped in the reply.

This Info Query command is optional - users may also place version or ID info into registers (explained in the next section). However, using a string is more flexible and strongly recommended.

