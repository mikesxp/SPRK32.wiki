The processor maintains 8 general-purpose registers.
The processor status (is a special register, like instruction pointer) contains six hardware flags:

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

Below is the entire instruction set:
```
; rN/rN = r0-r7
hlt

push flags
pop flags

stc
clc
sti
cli

int imm8

jmp rel24
call rel24

ret
iret

call rN
jmp rN

jz  rel16
jnz rel16
jo	rel16
jno	rel16
jc	rel16
jnc	rel16
js	rel16
jns	rel16

ja  rel16
; jae = jnc
; jb  = jc
jbe	rel16
jl	rel16
jle	rel16
jg	rel16
jge	rel16

mov rN, rN/imm8/imm16/imm32
movb rN, [imm32]
movh rN, [imm32]
movw rN, [imm32]

movb [imm32], rN
movh [imm32], rN
movw [imm32], rN

movb rN, [rN + disp8]
movh rN, [rN + disp8]
movw rN, [rN + disp8]

movb [rN + disp8], rN
movh [rN + disp8], rN
movw [rN + disp8], rN

movb rN, [rN]
movh rN, [rN]
movw rN, [rN]

movb [rN], rN
movh [rN], rN
movw [rN], rN

lea rN, [rM + disp8]

add rN, rN/imm8/imm16/imm32
adc rN, rN/imm8/imm16/imm32
sub rN, rN/imm8/imm16/imm32
sbc rN, rN/imm8/imm16/imm32

mul rN, rN/imm8/imm16/imm32
imul rN, rN/imm8/imm16/imm32
div rN, rN/imm8/imm16/imm32
idiv rN, rN/imm8/imm16/imm32

and rN, rN/imm8/imm16/imm32
or rN, rN/imm8/imm16/imm32
xor rN, rN/imm8/imm16/imm32
test rN, rN/imm8/imm16/imm32

shl rN, rN/imm8/imm16/imm32
shr rN, rN/imm8/imm16/imm32
sar rN, rN/imm8/imm16/imm32
rol rN, rN/imm8/imm16/imm32
ror rN, rN/imm8/imm16/imm32

bset rN, rN/imm8/imm16/imm32
bres rN, rN/imm8/imm16/imm32
cmp rN, rN/imm8/imm16/imm32

inc rN
dec rN
not rN
neg rN

mov rN, xr
mov xr, rN

mov sp, rN
mov rN, sp

add sp, rN/imm8/imm16/imm32
sub sp, rN/imm8/imm16/imm32

push rN
pop rN

sxb rN
sxh rN
```
