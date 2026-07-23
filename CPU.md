The processor maintains four general-purpose registers.

```
A    Primary accumulator
X    General-purpose register
Y    General-purpose register
I    Index register
```

The accumulator is intended for arithmetic, logical operations and communication with peripheral hardware.
The X and Y registers provide temporary storage during calculations and address manipulation.
The I register serves as the system index register and is primarily intended for indexed memory addressing.

The processor status is a special register (like instruction pointer) and contains six hardware flags:

**ZERO** <br>
Set whenever the result of an operation equals zero.

**SIGN** <br>
Reflects the most significant bit of the last arithmetic result.

**OVERFLOW** <br>
Indicates signed arithmetic overflow.

**CARRY** <br>
Indicates unsigned carry or borrow.

**INTERRUPT** <br>
Controls interrupt acceptance.

**HALTED** <br>
Indicates that processor execution has stopped until an external event occurs.

## Instruction set
Instructions are organized into functional classes rather than fixed execution units. This arrangement permits a small decoder while maintaining a versatile programming model suitable for systems software, games, and embedded applications.

Most arithmetic instructions operate on the Accumulator Register (A), while X, Y and I provide general-purpose storage and indexed addressing.

Below is the entire instruction set:
```
; Rn = A, X, Y, I
NOP
HALT
PUSHF
POPF

STC
CLC
STI
CLI

ADD A, imm8
ADC A, imm8
SUB A, imm8
SBC A, imm8

INT imm8

JMP imm8
JMP imm16
JMP imm32
CALL imm16
CALL imm32
RTS
RTI

JMP Rn

JZ imm32
JNZ imm32
JC imm32
JNC imm32
JS imm32
JNS imm32
JO imm32
JNO imm32

MOV Rn, Rn

MOV Rn, imm8
MOV Rn, imm16
MOV Rn, imm32

MOV Rn, [I + disp8] (8)
MOV Rn, [I + disp8] (16)
MOV Rn, [I + disp8] (32)

MOV [I + disp8], Rn (8)
MOV [I + disp8], Rn (16)
MOV [I + disp8], Rn (32)

MOV Rn, [I] (8)
MOV Rn, [I] (16)
MOV Rn, [I] (32)

MOV [I], Rn (8)
MOV [I], Rn (16)
MOV [I], Rn (32)

ADD A, Rn
ADC A, Rn
SUB A, Rn
SBC A, Rn

MUL A, Rn
IMUL A, Rn
DIV A, Rn
IDIV A, Rn

AND A, Rn
OR A, Rn
XOR A, Rn
AND A, imm8
OR A, imm8
XOR A, imm8

SHL A, Rn
SHR A, Rn
ROL A, Rn
ROR A, Rn

BIT Rn, imm8
SET Rn, imm8
RES Rn, imm8

INC Rn
DEC Rn
NOT Rn
NEG Rn

SHL A, imm8
SHR A, imm8
ROL A, imm8
ROR A, imm8

MOV SP, Rn
MOV Rn, SP

PUSH Rn
POP Rn

CMP A, Rn
CMP I, Rn
CMP A, imm
CMP I, imm
```
