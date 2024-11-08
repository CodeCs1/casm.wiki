# Syntax and Keywords

### Move instruction
```asm
[register/stack] <- [resgisters/stack/literal]
```
* Note: move instruction can't be used when using stack.

### Push & pop
Assume this character '&' is a stack pointer.
```asm
& < [register] // push register to stack
& > [register] // pop register to stack
& < regs       // pusha
& > regs       // popa
```

### Loop
This is same as ```time``` keyword in NASM
```asm
loop [number] => value
```