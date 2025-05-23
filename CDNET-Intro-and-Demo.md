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


## Register Read & Write

Similar to protocols like MODBUS, CDNET also supports a register map for configuration, control, and device status queries.

In CDNET, register addresses are actual memory offsets. For example, a uint32_t variable at address 0x0124 occupies 0x0124 to 0x0127.

The port number (or command ID) for register access is 5. The CDNET user payload format is:

```
read:       0x00, offset_16, len_8   | return [0x00, data]
read_dft:   0x01, offset_16, len_8   | return [0x00, data]
write:      0x20, offset_16 + [data] | return [0x00] on success
```

There are three subcommands:
 - read – read current value
 - read_dft – read default value
 - write – write a value (optional: if the high bit of write is set, no response is returned)

Example: Read a uint32_t at 0x0124 (multiple registers can also be accessed at once):

$\texttt{TX:}$
$\texttt{\color{#58d68d}{00 fe 06} \{ }
\color{#5dade2}{40 05} \{ } \color{#af7ac5}{00 \{ } 24 01 \{ } 04} \{ }
\color{#58d68d}{60 a0}}$

Breakdown:  
 - $\texttt{\color{#5dade2}{40}}$ = source port (or command sequence ID)
 - $\texttt{\color{#5dade2}{05}}$ = destination port (main command)
 - $\texttt{\color{#af7ac5}{00}}$ = subcommand: read
 - $\texttt{\color{#af7ac5}{24 01}}$ = address: 0x0124
 - $\texttt{\color{#af7ac5}{04}}$ = read 4 bytes
 - $\texttt{\color{#58d68d}{60 a0}}$ = CRC

Response:

$\texttt{RX:}$
$\texttt{\color{#58d68d}{fe 00 07} \{ }
\color{#5dade2}{05 40} \{ }
\color{#af7ac5}{00} \{ }
\color{#af7ac5}{04 03 02 01} \{ }
\color{#58d68d}{3f 87}}$

 - $\texttt{\color{#af7ac5}{00}}$ = no error (The high bits typically signal global errors like over-temperature, while the low 4 bits reflect command-specific errors)
 - $\texttt{\color{#af7ac5}{04 03 02 01}}$ = value: 0x01020304

Note: CDBUS source/destination addresses and CDNET ports are swapped in the reply.


Example: Write 0x01020304 to 0x0124:

$\texttt{TX:}$
$\texttt{\color{#58d68d}{00 fe 09} \{ }
\color{#5dade2}{40 05} \{ } \color{#af7ac5}{20 \{ } 24 01 \{ } 04 03 02 01} \{ }
\color{#58d68d}{59 4c}}$

 - $\texttt{\color{#af7ac5}{20}}$ = subcommand: write
 - The data to write follows directly after register address 0x0124, with as many bytes as needed.

Response:

$\texttt{RX:}$
$\texttt{\color{#58d68d}{fe 00 03} \{ }
\color{#5dade2}{05 40} \{ } \color{#af7ac5}{00} \{ }
\color{#58d68d}{34 40}}$

 - $\texttt{\color{#af7ac5}{00}}$ success, no error
 - No return data

Each device may define different registers, but common ones typically include settings like device address, baud rate, reset, and config save.

You can check specific device documentation or view registers using the GUI tool. For example, here's the register map of a stepper motor:

![cdbus_gui](https://github.com/dukelec/cdnet/assets/4454365/de2151b2-34d1-4b38-b9e5-97a3bb0e5711)

To move a stepper motor:

1. Enable motor (write 1 to the state register):

$\texttt{TX:}$
$\texttt{\color{#58d68d}{00 fe 06} \{ }
\color{#5dade2}{40 05} \{ } \color{#af7ac5}{20 \{ } b8 00 \{ } 01} \{ }
\color{#58d68d}{6a dd}}$  
$\texttt{RX:}$
$\texttt{\color{#58d68d}{fe 00 03} \{ }
\color{#5dade2}{05 40} \{ } \color{#af7ac5}{00} \{ }
\color{#58d68d}{34 40}}$

2. Write target position to tc_pos (trapezoidal motion profile), e.g., 0x01020304:

$\texttt{TX:}$
$\texttt{\color{#58d68d}{00 fe 09} \{ }
\color{#5dade2}{40 05} \{ } \color{#af7ac5}{20 \{ } a8 00 \{ } 04 03 02 01} \{ }
\color{#58d68d}{7b 80}}$  
$\texttt{RX:}$
$\texttt{\color{#58d68d}{fe 00 03} \{ }
\color{#5dade2}{05 40} \{ } \color{#af7ac5}{00} \{ }
\color{#58d68d}{34 40}}$
