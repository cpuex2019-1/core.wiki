# Specification of Nikujaga Architecture


## Mnemonic -> Byte code  
R format ... op(6) rs(5) rt(5) rd(5) shamt(5) funct(6)  
I format ... op(6) rs(5) rt(5) address/immediate(16)  
J format ... op(6) address(26)  

\* ... syntax sugar  

### Arithmetric & Logic
| Instruction | op | rd | rs | rt | shamt | funct |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| ADD rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 100000 |
| ADDI rt, rs, immediate | 001000 | ttttt | sssss | mmmmm | mmmmm | mmmmmm |
| SUB rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 100010 |
| MUL rd, rs, rt | 011100 | ddddd | sssss | ttttt | 00000 | 000010 |
| DIV rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00010 | 011010 |
| MOD rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00011 | 011010 |
| SLT rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 101010 |
| AND rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 100100 |
| ANDI rt, rs, immediate | 001100 | ttttt | sssss | mmmmm | mmmmm | mmmmmm |
| OR rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 100101 |
| ORI rt, rs, immediate | 001101 | ttttt | sssss | mmmmm | mmmmm | mmmmmm |
| NOR rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 100111 |
| XOR rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 100110 |
| XORI rt, rs, immediate | 001110 | ttttt | sssss | mmmmm | mmmmm | mmmmmm |
| SRA rd, rt, sb | 000000 | ddddd | 00000 | ttttt | bbbbb | 000011 |
| SRL rd, rt, sb | 000000 | ddddd | 00000 | ttttt | bbbbb | 000010 |
| SLL rd, rt, sb | 000000 | ddddd | 00000 | ttttt | bbbbb | 000000 |

// m -> immediate  


### Data Move (Yet)
| Instruction | op | rd | rs | rt | shamt | funct |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| LW rt, offset(base) | 100011 | ttttt | bbbbb | fffff | fffff | ffffff |
| LB rt, offset(base) | 100000 | ttttt | bbbbb | fffff | fffff | ffffff |
| SW rt, offset(base) | 101011 | ttttt | bbbbb | fffff | fffff | ffffff |
| SB rt, offset(base) | 101000 | ttttt | bbbbb | fffff | fffff | ffffff |
| *MOV rt, rs| 000000 | ttttt | sssss | 00000 | 00000 | 100000 |

// b -> base  
// f -> offset  

### Branch
|Instruction | op | rd | rs | rt | shamt | funct |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| BC offset | 110010 | fffff | fffff | fffff | fffff | ffffff |
| BEQ rs rt offset | 000100 | sssss | ttttt | fffff | fffff | ffffff |
| BNE rs rt offset | 000101 | sssss | ttttt | fffff | fffff | ffffff |
| J address | 000010 | aaaaa | aaaaa | aaaaa | aaaaa | aaaaaa |
| JR rs | 000000 | 00000 | sssss | 00000 | hhhhh | 001001 |
| JAL address | 000011 | aaaaa | aaaaa | aaaaa | aaaaa | aaaaaa |
| JALR rt rs | 000000 | ttttt | sssss | 00000 | hhhhh | 001001 |


// a -> address  
// h -> hint (to be ignored)  

### Other
| Instruction | op | rd | rs | rt | shamt | funct |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| NOP | 000000 | 00000 | 00000 | 00000 | 00000 | 000000 |
| OUT rs | 111111 | 00000 | sssss | ***** | ***** | ****** |


## Opecode list

### R format
### I format
### J format

| Instruction | opcode | format |
|:-:|:-:|:-:|
| NOP | 000000 | R |
| ADD | 000000 | R |
| SUB | 000000 | R |
| DIV | 000000 | R |
| MOD | 000000 | R |
| SLT | 000000 | R |
| AND | 000000 | R |
| OR | 000000 | R |
| NOR | 000000 | R |
| XOR | 000000 | R |
| SRA | 000000 | R |
| SRL | 000000 | R |
| SLL | 000000 | R |
| *MOV | 000000 | *R |
| BNE | 000000 | R |
| JR | 000000 | R |
| JALR | 000000 | R |

| J | 000010 | J |
| JAL | 000011 | J |
| BEQ | 000100 | R |
| BNE | 000101 | R |
| ADDI | 001000 | I |
| ANDI | 001100 | I |
| ORI | 001101 | I |
| XORI | 001110 | I |
| MUL | 011100 | R |
| LB | 100000 | I |
| LW | 100011 | I |
| SB | 101000 | I |
| SW | 101011 | I |
| BC | 110010 | R |
| OUT | 111111 | R |