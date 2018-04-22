## Packets <id> <Client/Server/Both>

### hello 01 C

sent until server acks
```
0000   01 02 00 2a 30 c0 a8 86 80 00 00 00 00 00 00 40  ...*0..........@
0010   c0 02 00 2a 30 c0 a8 86 80 00 00 00 00 00 00 40  ...*0..........@
0020   c0 00 00 00 bc                                   .....
```

```
hello = 0x01 server_addr_a:sockaddr-in server_addr_a:sockaddr-in stuff
sockaddr-in = 0x02 0x00 port addr padding
port = 2a 30 // 10800
addr = c0 a8 86 80 // 192.168.134.128
padding = 00 00 00 00 00 00 c0 02 // 8 bytes padding
stuff = 00 00 00 bc // unknown
```

On connection as a player server_addr_a and server_addr_a are the same, on connection as spec they can be different, used to redirect for the spec chain and UDP hole punching.

### olleh 03 S
sent for every received hello packet
```
0000   03                                               .
```
```
olleh = 0x03
```

### ping 04 B
sent every 0.5s after connection
```
0000   04 01 00 00 00                                   .....
```
at the beginning the server may send a few
```
0000   04 20 00 00 00                                   . ...
```
```
ping = 0x04 stuff
stuff = 01 00 00 00 // sometimes 20 00 00 00
```

Ping, tests if connection is alive

### init-request 05 C
sent by the client after an olleh

for a spec request:
```
0000   05 64 73 65 d9 ff c4 6e 48 8d 7c a1 92 31 34 72  .dse...nH.|..14r
0010   95 00 00 01 3a 28 00 6a 30 00 00 10 3f 12 00 00  ....:(.j0...?...
0020   00 20 00 00 00 00 00 00 00 51 39 44 00 4a 02 72  . .......Q9D.J.r
0030   07 00 00 00 00 00 00 00 00 33 01 00 00 12 00 00  .........3......
0040   00                                               .
```

for a game request:
```
0000   05 64 73 65 d9 ff c4 6e 48 8d 7c a1 92 31 34 72  .dse...nH.|..14r
0010   95 00 00 01 3a 28 00 6a 30 01 18 77 78 78 78 78  ....:(.j0..wxxxx
0020   77 78 77 78 77 78 77 78 77 78 77 78 78 77 78 77  wxwxwxwxwxwxxwxw
0030   78 77 78 00 00 00 00 00 00 33 01 00 00 12 00 00  xwx......3......
0040   00                                               .
```
here wxxxxwxwxwxwxwxwxxwxwxwx is the client profile name. another one:
```
0000   05 64 73 65 d9 ff c4 6e 48 8d 7c a1 92 31 34 72  .dse...nH.|..14r
0010   95 00 00 01 9f 28 00 53 30 01 0d 77 78 74 65 73  .....(.S0..wxtes
0020   74 70 72 6f 66 69 6c 65 00 51 39 44 00 39 02 a5  tprofile.Q9D.9..
0030   04 00 00 00 00 00 00 00 00 33 01 00 00 12 00 00  .........3......
0040   00                                               .
```
here wxtestprofile is the client profile name. another one:
```
0000   05 64 73 65 d9 ff c4 6e 48 8d 7c a1 92 31 34 72  .dse...nH.|..14r
0010   95 00 00 01 9f 28 00 53 30 01 01 30 00 12 00 00  .....(.S0..0....
0020   00 20 00 00 00 00 00 00 00 51 39 44 00 39 02 21  . .......Q9D.9.!
0030   0d 00 00 00 00 00 00 00 00 33 01 00 00 12 00 00  .........3......
0040   00                                               .
```
here 0 is the client profile name

another one:
```
0000   05 64 73 65 d9 ff c4 6e 48 8d 7c a1 92 31 34 72  .dse...nH.|..14r
0010   95 00 e0 01 8d 28 00 37 30 01 01 30 00 12 00 00  .....(.70..0....
0020   00 20 00 00 00 00 00 00 00 51 39 44 00 4a 02 77  . .......Q9D.J.w
0030   0a 00 00 00 00 00 00 00 00 33 01 00 00 12 00 00  .........3......
0040   00                                               .
```
another one:
```
0000   05 64 73 65 d9 ff c4 6e 48 8d 7c a1 92 31 34 72  .dse...nH.|..14r
0010   95 00 e0 01 8d 28 00 37 30 01 01 30 00 12 00 00  .....(.70..0....
0020   00 20 00 00 00 00 00 00 00 51 39 44 00 4a 02 7c  . .......Q9D.J.|
0030   0a 00 00 00 00 00 00 00 00 33 01 00 00 12 00 00  .........3......
0040   00                                               .
```
another one, without linking SWR to soku:
```
0000   05 46 c9 67 c8 ac f2 44 4d b8 b1 ec ee d4 d5 40  .F.g...DM......@
0010   4a 9d 18 01 e1 28 00 e5 30 01 01 30 00 12 00 00  J....(..0..0....
0020   00 20 00 00 00 00 00 00 00 51 39 44 00 4a 02 59  . .......Q9D.J.Y
0030   02 00 00 00 00 00 00 00 00 33 01 00 00 12 00 00  .........3......
0040   00                                               .
```


```
init-request = 0x05 (begin-stuff-with-swr/begin-stuff-without-swr) common-stuff (spec-request / game-request) padding
begin-stuff-swr = 64 73 65 d9 ff c4 6e 48 8d 7c a1 92 31 34 72 95 00
begin-stuff-without-swr = 46 c9 67 c8 ac f2 44 4d b8 b1 ec ee d4 d5 40 4a 9d
common-stuff = ?? 01 ?? 28 00 ?? 30
spec-request = 0x00 ??*
game-request = 0x01 <client_nick_length> <client_nick> 0x00
padding = ??* // pad until the message is 65 bytes long
```

### init-response 06 S
sent after a init-request if no game is in progress
the first init-response packet:
```
0000   06 00 13 00 00 10 00 00 00 44 00 0e a1 70 72 6f  .........D...pro
0010   66 69 6c 65 31 70 00 00 00 00 00 a8 41 00 00 00  file1p......A...
0020   00 00 00 28 c2 00 00 00 00 00 00 28 42 77 78 78  ...(.......(Bwxx
0030   78 78 77 78 77 78 77 78 77 78 77 78 77 78 78 77  xxwxwxwxwxwxwxxw
0040   78 77 78 77 78 00 00 00 00 00 00 a8 42 00 00 00  xwxwx.......B...
0050   00                                               .
```
here wxxxxwxwxwxwxwxwxxwxwxwx is the client profile name and profile1p is the server profile name

another one:
```
0000   06 00 13 00 00 10 00 00 00 44 00 0e a1 77 78 67  .........D...wxg
0010   75 65 73 74 00 0e 00 00 00 04 00 00 00 0d 00 00  uest............
0020   00 06 00 00 00 10 00 00 00 02 00 00 00 30 00 00  .............0..
0030   00 05 00 00 00 0f 00 00 00 04 00 00 00 0d 00 00  ................
0040   00 06 00 00 00 19 00 00 00 01 00 00 00 00 00 00  ................
0050   00                                               .
```
another one:
```
0000   06 00 00 00 00 10 00 00 00 44 00 0f a1 77 78 67  .........D...wxg
0010   75 65 73 74 00 00 00 00 00 1e 00 28 00 00 00 00  uest.......(....
0020   00 c8 2f bc 0e 68 35 bc 0e de 00 05 00 30 00 08  ../..h5......0..
0030   03 d0 1c 90 01 10 7e b7 0e 02 00 23 02 00 00 00  ......~....#....
0040   00 80 00 80 00 00 00 00 00 00 00 00 00 00 00 00  ................
0050   00                                               .
```
another one, without SWR on the server:
```
0000   06 00 13 00 00 10 00 00 00 44 00 0e a1 77 78 67  .........D...wxg
0010   75 65 73 74 00 00 00 00 00 00 00 80 3f 00 00 00  uest........?...
0020   00 00 00 00 c0 00 00 00 00 00 00 00 40 30 00 00  ............@0..
0030   00 00 00 40 c0 00 00 00 00 00 00 40 40 00 00 00  ...@.......@@...
0040   00 00 00 80 c0 00 00 00 00 00 00 80 40 01 00 00  ............@...
0050   00                                               .
```

after the first init-response packet some others are sent (why?):
```
0000   06 00 13 00 00 10 00 00 00 00 00 0e a1           .............
```
another one:
```
0000   06 00 00 00 00 10 00 00 00 00 00 0f a1           .............
```

```
init-response = 0x06 begin-stuff (/server_nick:nick client_nick:nick swr)
begin-stuff = 00 ?? 00 00 10 00 00 00 size 00 ?? a1
size = ?? // length of everything after begin-stuff
nick = <nickname> 0x00 nick-padding
nick-padding = ??* // pad until nick+0x00+nick-padding is 32 bytes long
swr = swr_enabled / swr_disabled // flag for whether the game server has access to SWR
swr_enabled = 00 00 00 00
swr_disabled = 01 00 00 00
```

### init-error-response 07 S
send after a init-request on error

if spectating is not allowed
```
0000   07 00 00 00 00                                   .....
```
if you want to spectate and the game has not started
or you want to play and the game has started
```
0000   07 01 00 00 00                                   .....
```
```
init-error-response = 0x07 (spectate-not-allowed / wrong-start-state)
spectate-not-allowed = 00 00 00 00
wrong-start-state = 01 00 00 00
```

### forward 08 S
sent after a init-request when the game is actually hosted on another server (??? how can this happen?)
```
0000   08 01 00 00 00 02 00 e5 95 4c da c0 b3 00 00 00  .........L......
0010   00 00 00 00 00 00 00 00 00 10 00 00 88 c1 fe 03  ................
0020   00 00 da 02 58 99 ff 03 00 00 00 00 00 31 32 2e  ....X........12.
0030   33 20 46 72 00 00 00 00 fa 0a 00 00 dc f3 be 12  3 Fr............
0040   00 10 00 00 00                                   .....
```
```
forward = 0x08 begin-stuff new_server:sockaddr-in stuff
begin-stuff = 01 00 00 00
sockaddr-in = 0x02 0x00 port addr padding
port = e5 95 // 58773
addr = 4c da c0 b3 // 76.218.192.179
padding = 00 00 00 00 00 00 00 00 // 8 bytes padding
stuff = ??* // maybe this is a padding for a 69-byte message
```
### quit 0b B
```
0000   0b                                               .
```
```
quit = 0x0b
```
quit message, sent by the peer who exits, the other peer sends it too when it receives it

### server-input 0d S

e.g.
```
0000   0d 03 03 01 00 00 03 10 00 00 00 00 00 00 00 00  ................
0010   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
0020   00 00 00 00 00 00 00 00                          ........
```
...
```
0000   0d 03 05 01 00 00 03 14 00 00 00 00 00 00 00 00  ................
0010   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
0020   00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
```

WIP. this is mostly similar with client-input but there are a few differences
```
server-input = 0x0e (normal-input)
normal-input = 0x03 counter normal-input-type input-state-buffer
counter = ?? ?? ?? ?? // starts at 01 00 00 00, increases by 1 every time this message is sent
normal-input-type = character-select-type / playing-type
character-select-type = 0x03 // count of input states varies (somewhat loops between 2 and 16 ish)
playing-type = 0x05 // count of input states starts at 1 on first frame, then increases by 1 on each frame until it reaches and stays at 12
input-state-buffer = ?? (server:input-state client:input_state)* // first byte is count of input states in this message
input-state = ?? ?? // bitwise or of values of all pressed keys on the frame, depends on the normal-input-type
```
during character select and stage select (character-select-type):
```
dash   = 0b00000000 0b00000001 (0x00 0x01)
a      = 0b00000000 0b00000010 (0x00 0x02)
up     = 0b00000001 0b00000000 (0x01 0x00)
down   = 0b00000010 0b00000000 (0x02 0x00)
left   = 0b00000100 0b00000000 (0x04 0x00)
right  = 0b00001000 0b00000000 (0x08 0x00)
z/pad0 = 0b00010000 0b00000000 (0x10 0x00)
x/pad1 = 0b00100000 0b00000000 (0x20 0x00)
c/pad2 = 0b01000000 0b00000000 (0x40 0x00)
a/pad3 = 0b10000000 0b00000000 (0x80 0x00)
```
during normal play (playing-type):
```
a+b    = 0b00000000 0b00000001 (0x00 0x01)
b+c    = 0b00000000 0b00000010 (0x00 0x02)
up     = 0b00000001 0b00000000 (0x01 0x00)
down   = 0b00000010 0b00000000 (0x02 0x00)
left   = 0b00000100 0b00000000 (0x04 0x00)
right  = 0b00001000 0b00000000 (0x08 0x00)
a      = 0b00010000 0b00000000 (0x10 0x00)
b      = 0b00100000 0b00000000 (0x20 0x00)
c      = 0b01000000 0b00000000 (0x40 0x00)
dash   = 0b10000000 0b00000000 (0x80 0x00)
```

the input-state-buffer stores the input-state of the past N frames (N being the size of the buffer). the first input-state is the one of the most recent frame, and the next one is the one of the previous frame, etc. however the server and client frames are interleaved, so schematically it looks like:
server_state_10 client_state_10 server_state_09 client_state_09 ...


e.g. if the client pressed A for one frame, he get the following input-state-buffer (supposing it has already reached the size of 10, during normal play):
```
0x00 0x02 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00
0x00 0x00 0x00 0x02 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00
0x00 0x00 0x00 0x00 0x00 0x02 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00
0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x02 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00
0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x02 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00
// ...you get the idea
```



during character select and stage select (character-select-type):
```
dash   = 0b00000000 0b00000001 (0x00 0x01)
a      = 0b00000000 0b00000010 (0x00 0x02)
up     = 0b00000001 0b00000000 (0x01 0x00)
down   = 0b00000010 0b00000000 (0x02 0x00)
left   = 0b00000100 0b00000000 (0x04 0x00)
right  = 0b00001000 0b00000000 (0x08 0x00)
z/pad0 = 0b00010000 0b00000000 (0x10 0x00)
x/pad1 = 0b00100000 0b00000000 (0x20 0x00)
c/pad2 = 0b01000000 0b00000000 (0x40 0x00)
a/pad3 = 0b10000000 0b00000000 (0x80 0x00)
```
during normal play (playing-type):
```
a+b    = 0b00000000 0b00000001 (0x00 0x01)
b+c    = 0b00000000 0b00000010 (0x00 0x02)
up     = 0b00000001 0b00000000 (0x01 0x00)
down   = 0b00000010 0b00000000 (0x02 0x00)
left   = 0b00000100 0b00000000 (0x04 0x00)
right  = 0b00001000 0b00000000 (0x08 0x00)
a      = 0b00010000 0b00000000 (0x10 0x00)
b      = 0b00100000 0b00000000 (0x20 0x00)
c      = 0b01000000 0b00000000 (0x40 0x00)
dash   = 0b10000000 0b00000000 (0x80 0x00)
```
### client-input 0e C
sent every 0.016s ish (frame) by the client

during connection loading, and when a match has ended and the client has completed the "replay save" dialog and waits for the server to do it too
```
0000   0e 01 03                                         ...
```

on normal frames
```
0000   0e 03 a3 bc 01 00 03 01 00 00                    ..........
```

during match loading, alternates between
```
0000   0e 08                                            ..
```
and
```
0000   0e 05                                            ..
```

at some point during loading, this is sent: (maybe this is deck data etc)
```
0000   0e 04 1b 01 50 00 7c 20 00 f6 14 64 00 64 00 65  ....P.| ...d.d.e
0010   00 65 00 66 00 66 00 67 00 67 00 c8 00 c8 00 c8  .e.f.f.g.g......
0020   00 c8 00 c9 00 c9 00 c9 00 c9 00 cb 00 cb 00 cb  ................
0030   00 cb 00 00 41 03 3c f7 9e 15 24                 ....A.<...$
```

WIP the input state buffer size depends on the sokuroll parameters?
```
client-input = 0x0e (wait-input / normal-input / single-input / payload-input)
wait-input = 0x01 0x03
single-input = 0x08 / 0x05 // idk what those are
payload-input = ??* // todo, maybe deck data etc
normal-input = 0x03 counter normal-input-type input-state-buffer
counter = ?? ?? ?? ?? // starts at 01 00 00 00, increases by 1 every time this message is sent
normal-input-type = character-select-type / playing-type
character-select-type = 0x03 // count of input states is always 1
playing-type = 0x05 // count of input states starts at 1 on first frame, then increases by 1 on each frame until it reaches and stays at 10
input-state-buffer = ?? input-state* // first byte is count of input states in this message
input-state = ?? ?? // bitwise or of values of all pressed keys on the frame, depends on the normal-input-type
```
during character select and stage select (character-select-type):
```
dash   = 0b00000000 0b00000001 (0x00 0x01)
a      = 0b00000000 0b00000010 (0x00 0x02)
up     = 0b00000001 0b00000000 (0x01 0x00)
down   = 0b00000010 0b00000000 (0x02 0x00)
left   = 0b00000100 0b00000000 (0x04 0x00)
right  = 0b00001000 0b00000000 (0x08 0x00)
z/pad0 = 0b00010000 0b00000000 (0x10 0x00)
x/pad1 = 0b00100000 0b00000000 (0x20 0x00)
c/pad2 = 0b01000000 0b00000000 (0x40 0x00)
a/pad3 = 0b10000000 0b00000000 (0x80 0x00)
```
during normal play (playing-type):
```
a+b    = 0b00000000 0b00000001 (0x00 0x01)
b+c    = 0b00000000 0b00000010 (0x00 0x02)
up     = 0b00000001 0b00000000 (0x01 0x00)
down   = 0b00000010 0b00000000 (0x02 0x00)
left   = 0b00000100 0b00000000 (0x04 0x00)
right  = 0b00001000 0b00000000 (0x08 0x00)
a      = 0b00010000 0b00000000 (0x10 0x00)
b      = 0b00100000 0b00000000 (0x20 0x00)
c      = 0b01000000 0b00000000 (0x40 0x00)
dash   = 0b10000000 0b00000000 (0x80 0x00)
```

the input-state-buffer stores the input-state of the past N frames (N being the size of the buffer). the first input-state is the one of the most recent frame, and the next one is the one of the previous frame, etc.

e.g. if you press A for one frame, you get the following input-state-buffer (supposing it has already reached the size of 10, during normal play):
```
0x00 0x02 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00
0x00 0x00 0x00 0x02 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00
0x00 0x00 0x00 0x00 0x00 0x02 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00
0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x02 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00
0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x02 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00
// ...you get the idea
```
### time 10 B
sent every 0.1s ish
```
0000   10 0d 0b 00 00 0a bc a1 00                       ......... 
```
```
time = 0x10 counter timestamp
counter = ?? ?? ?? ?? // starts at 01 00 00 00, increases by 1 every time this message is sent
timestamp = ?? ?? ?? ?? // number of elapsed milliseconds since arbitrary origin
```
this message is sent periodically by the client and server, probably to measure latency. it expects an time-ack response with the same content

### time-ack 11 B
sent every 0.1s ish
```
0000   11 0d 0b 00 00 0a bc a1 00                       ......... 
```
```
time-ack = 0x11 counter timestamp
counter = ?? ?? ?? ?? // the same as the counter of the corresponding time message
timestamp = ?? ?? ?? ?? // the same as the timestamp of the corresponding time message
```
this is sent back by the peer which receives a time message, with the same body as the time message (except for the first byte/header)

### sokuroll-settings 13 S
sent by the server at some point during connection to send the current sokuroll server settings
```
0000   13 02 06                                         ...
```
```
sokuroll-settings = 0x13 maximum-rollback initial-delay
maximum-rollback = ?? // the MaximumRollback sokuroll value set in the server (MaximumRollback is the maximum number of frames that the game can roll back on each pass)
initial-delay = ?? // the InitialDelay sokuroll value set in the server (InitialDelay corresponds to the input delay in frames)
```
### sokuroll-settings-ack 14 C
sent by the client when it receives a sokuroll-settings to ack it
```
0000   14                                               .
```
```
sokuroll-settings-ack = 0x14
```
