# Specification of Nikujaga Architecture

## Mnemonic -> Byte code  
R format ... op(6) rs(5) rt(5) rd(5) shamt(5) funct(6)  
I format ... op(6) rs(5) rt(5) address/immediate(16)  
J format ... op(6) address(26)  

### Arithmetric
|ADD rd, rs, rt | 000000 | rs | rt | rd | 00000 | 100000 |
|---|---|---|---|---|---|---|
|ADD rd, rs, rt | 000000 | rs | rt | rd | 00000 | 100000 |
|ADD rd, rs, rt | 000000 | rs | rt | rd | 00000 | 100000 |
|ADD rd, rs, rt | 000000 | rs | rt | rd | 00000 | 100000 |
|ADD rd, rs, rt | 000000 | rs | rt | rd | 00000 | 100000 |
|ADD rd, rs, rt | 000000 | rs | rt | rd | 00000 | 100000 |
|ADD rd, rs, rt | 000000 | rs | rt | rd | 00000 | 100000 |
|ADD rd, rs, rt | 000000 | rs | rt | rd | 00000 | 100000 |
|ADD rd, rs, rt | 000000 | rs | rt | rd | 00000 | 100000 |
|ADD rd, rs, rt | 000000 | rs | rt | rd | 00000 | 100000 |
|ADD rd, rs, rt | 000000 | rs | rt | rd | 00000 | 100000 |

ADDI rt rs immediate
001000 rs rt immediate

SUB // fill later

SUBI // fill later

MUL rs, 
011100 rs rt rd 0000 000010

DIV
000000 rs rt rd 
