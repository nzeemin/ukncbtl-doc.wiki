## Emulator state image format
File extension: .uknc

    Offset Size
       0    32 bytes  - Header
      32   128 bytes  - Board status
     160    64 bytes  - CPU status
     224    64 bytes  - PPU status
     288    64 bytes  - CPU memory/IO
     352    64 bytes  - PPU memory/IO
     416    96 bytes  - reserved
     512    --        - end of the header
     512   32 Kbytes  - ROM image
           64 Kbytes * 3  - RAM planes 0, 1, 2
       ------
       229888 bytes = 224.5 Kbytes

## Header format
     4 bytes        "UKNC"  - header 1
     4 bytes        "BTL!"  - header 2
     4 bytes        01 00 01 00  - state image format version 1.1
     4 bytes        229888  - image size in bytes
     4 bytes        UKNC uptime, seconds, from turn on or reset
     12 bytes       Not used
     --------
     32 bytes

## Board status format
    Offset Size
      32     2    timer value
      34     2    timer reload value
      36     2    timer flags
      38     2    timer divider
      40    12    CPU channels TX
      52     8    CPU channels RX
      60     8    PPU channels TX
      68    12    PPU channels RX
      80     1    Chancel 0 disabled
      81     1    CPU IRQ reset
      82     1    not used
      83     1    scanned key value
      84    32    keyboard matrix
     116     2    multiply value
     118    12    freq_per
     130    12    freq_out
     142    12    freq_enable
     160    64    CPU status
     224    64    PPU status
     288    64    CPU memory/IO controller status
     352    64    PPU memory/IO controller status

## CPU/PPU status format
    Offset Size
       0     2    PSW
       2    16    Registers R0-R7
      18     2    PC'
      20     2    PSW'
      22     2    Stopped flag (0/1)
      24     2    Internal tick count
      26     1    Flags for modes
                  bit0 - Step Mode
                  bit1 - Bus Error
                  bit2 - HALT pin
                  bit3 - DLCO pin
                  bit4 - ALCO pin
                  bit5 - WAIT mode
      27     1    Flags for interrupt requests (1)
                  bit0 - STRT rq
                  bit1 - RPLY rq
                  bit2 - ILLG rq
                  bit3 - RSVD rq
                  bit4 - TBIT rq
                  bit5 - ACLO rq
                  bit6 - HALT rq
                  bit7 - EVNT rq
      28     1    Flags for interrupt requests (2)
                  bit0 - FIS rq
                  bit1 - BPT rq
                  bit2 - IOT rq
                  bit3 - EMT rq
                  bit4 - TRAP rq
                  bit5 - ALCO reset
                  bit6 - EVNT reset
      29     1    VIRQ reset request
      30     2    Reserved
      32    32    VIRQ vectors
      --------
            64 bytes

