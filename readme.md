## BITPADS

**Logic of Bitpads**

A Bitpad is a transmissible record composed entirely in binary.

Every bitpad begins with the same set of 8 flags, ensuring that initial transmission can be contained within a standard byte 
(8-bit) sequence which UART/serial systems require.

The first 4 flags that initiate a bitpad transmission are:
1. Wave or Record? Off or On?
2. Pad Off or On?
3. Record Flags Off or On?
4. Message
5. Task
6. Time
7. Note
8. Count

A "Wave" is the simplest, rawest form of purposeful transmission. Waves consist only of flag sequences. Waves communicate 
instructions from one device to another using individual True or False flags, or by means of alternating sets of bits, or a 
combination of the two. The ordering of flags is achieved in 3 main ways.

1. Hard-coded between two devices via a controlling system
2. Setup Signal via the preceding transmission
3. Wave Sequence via the subsequent transmission

The 2nd flag confirms if the Record is to be treated as a full Bitpad with the powers and permissions which its controlling system 
may provide for. If Flag 1 is On and Flag 2 is Off, then the transmission is treated as a plain record, equivalent to a log.

If Flag 1 and 2 are set to On but Flag 3 is set to Off ("No Record Flags"), then bits 5,6,7,8 are set to Off and the bitpad 
prepares to read all remaining content from just the Message Sequence.

If Flags 1, 2 and 3 are set to On, then bits 5,6,7,8 are optionally set to On or Off as the particular bitpad requires and the 
device prepares to read those sequences in turn.

Flag 4 ("Message") can be set to On or Off for a Wave. It may be set to Off when Flag 1 is On and Flag 2 is Off but only when Flag 
3 is On.
