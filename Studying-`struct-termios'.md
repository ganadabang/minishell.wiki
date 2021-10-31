### lldb *(struct termios *)ptr
#### stdin, stdout, stderr
<img src = "https://media.discordapp.net/attachments/790600784110813264/904330291416530954/Untitled.png?width=786&height=1027" width="750"/>

#### not opened fd
<img src = "https://media.discordapp.net/attachments/790600784110813264/904330284449824818/Untitled_1.png" width="750"/>


### Find set flags

#### Using Calculator -Programmer Mode
<img src = "https://media.discordapp.net/attachments/790600784110813264/904330271711723570/Screen_Shot_2021-10-30_at_2.34.14_PM.png" width="750"/>

#### Results
```c
iflag 11010

0000 0000, 0000 0000, 0000 0000, 0000 0000,
0000 0000, 0000 0000, 0010 1011, 0000 0010

2, 100, 200, 800, 2000

BRKINT          0x00000002      /* map BREAK to SIGINTR */
ICRNL           0x00000100      /* map CR to NL (ala CRMOD) */
IXON            0x00000200      /* enable output flow control */
IXANY           0x00000800      /* any char will restart after stop */
IMAXBEL         0x00002000      /* ring bell on input queue full */

oflag 3

0000 0000, 0000 0000, 0000 0000, 0000 0000,
0000 0000, 0000 0000, 0000 0000, 0000 0011

1, 2

OPOST           0x00000001      /* enable following output processing */
ONLCR           0x00000002      /* map NL to CR-NL (ala CRMOD) */

cflag 19200
 
0000 0000, 0000 0000, 0000 0000, 0000 0000,
0000 0000, 0000 0000, 0100 1011, 0000 0000

100, 200, 400, 4000

CS8             0x00000300      /* character size mask 8 bits */
CREAD           0x00000800      /* enable receiver */
HUPCL           0x00004000      /* hang up on last close */

lflag 1483

0000 0000, 0000 0000, 0000 0000, 0000 0000,
0000 0000, 0000 0000, 0000 0101, 1100 1011

1,2,4,40,80,100,400
ECHOKE          0x00000001      /* visual erase for line kill */
ECHOE           0x00000002      /* visually erase chars */
ECHOK           0x00000004      /* echo NL after line kill */
ECHOCTL         0x00000040      /* echo control chars as ^(Char) */
ISIG            0x00000080      /* enable signals INTR, QUIT, [D]SUSP */
ICANON          0x00000100      /* canonicalize input lines */
IEXTEN          0x00000400      /* enable DISCARD and LNEXT */
```

### Reference
man
- termios   
https://www.gnu.org/software/libc/manual/html_node/Low_002dLevel-Terminal-Interface.html. 
https://www.gnu.org/software/libc/manual/html_node/Special-Characters.html. 
- termcap  
https://www.gnu.org/software/termutils/manual/termcap-1.3/html_chapter/termcap_2.html. 