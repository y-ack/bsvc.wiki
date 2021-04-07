# Install
Depends:
 - tcl (can check `which wish`)
 - tk
 - gcc
 - g++

```sh
apt-get install tcl
cd src
make -f Makefile.Linux
```

# Run
assemble your program:
```sh
68kasm -l program.X68 # -l creates listing file for use with EASY68k
```

not sure how best to automate the simulator.  you might try an `expect` script.
```sh
#!/usr/bin/env expect                                                               
spawn sim68000
expect "Ready!"
send "AttachDevice 0 RAM {BaseAddress = 0x0 Size = 0x1000000}\n"
send "LoadProgram 0 {program.S68}\n"
send "SetRegister PC 1000\n"
send "SetRegister A7 1000000\n"
send "SetRegister A7' 1000000\n"
expect "Ready!"
expect "Ready!"
expect "Ready!"
expect "Ready!"
expect "Ready!"
send "Run {}\n"
expect "Ready!"
```

SIMHALT will report `Execution stopped: BREAK instruction` but it's still SIMHALT.

`Step n` can also be used to run n instructions and print the trace.