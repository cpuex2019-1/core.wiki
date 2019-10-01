# Specification of Nikujaga Architecture

## Mnemonic -> Byte code  
R format ... op(6) rs(5) rt(5) rd(5) shamt(5) funct(6)  
I format ... op(6) rs(5) rt(5) address/immediate(16)  
J format ... op(6) address(26)  

!!! WILL BE CHANGED !!!

### Arithmetric & Logic (Yet)
|Instruction | op | rs | rt | rd | shamt | funct |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|ADD rd, rs, rt | 000000 | sssss | ttttt | ddddd | 00000 | 100000 |
|ADDI rd, rs, immediate | 001000 | sssss | ttttt | iiiii | iiiii | iiiiii |
|SUB rd, rs, rt | 000000 | sssss | ttttt | ddddd | 00000 | 100010 |
|MUL rd, rs, rt | 011100 | sssss | ttttt | ddddd | 00000 | 000010 |
|DIV rd, rs, rt | 000000 | sssss | ttttt | ddddd | 00010 | 011010 |
|MOD rd, rs, rt | 000000 | sssss | ttttt | ddddd | 00011 | 011010 |
|AND rd, rs, rt | 000000 | sssss | ttttt | ddddd | 00000 | 100100 |
|ANDI rd, rs, immediate | 001100 | sssss | ttttt | iiiii | iiiii | iiiiii |
|OR rd, rs, rt | ****** | sssss | ttttt | ddddd | ***** | ****** |
|ORI rd, rs, immediate | 000000 | sssss | ttttt | iiiii | iiiii | iiiiii |
|SRA rd, rs, sb | 000000 | 00000 | ttttt | ddddd | bbbbb | 000011 |
|SRL rd, rs, sb | 000000 | 00000 | ttttt | ddddd | bbbbb | 000010 |
|SLA rd, rs, sb | 000000 | 00000 | ttttt | ddddd | bbbbb | ****** |
|SLL rd, rs, sb | 000000 | 00000 | ttttt | ddddd | bbbbb | ****** |

### Data Move (Yet)
|Instruction | op | rs | rt | rd | shamt | funct |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|LW rt offset(base) | 100000 | bbbbb | rt | fffff | fffff | ffffff |
|LB rt offset(base) | ****** | ***** | ***** | ***** | ****** | ****** |
|SW rt offset(base) | ****** | ***** | ***** | ***** | ****** | ****** |
|SB rt offset(base) | ****** | ***** | ***** | ***** | ****** | ****** |
|MOV ***** | ****** | ***** | ***** | ***** | ***** | ****** |


### Branch (Yet)
|Instruction | op | rs | rt | rd | shamt | funct |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|BC offset | 110010 | fffff | fffff | fffff | fffff | ffffff |
|BEQ rs rt offset | 000100 | sssss | ttttt | fffff | fffff | ffffff |
|BNE rs rt offset | 000101 | sssss | ttttt | fffff | fffff | ffffff |
|J address | 000010 | aaaaa | aaaaa | aaaaa | aaaaa | aaaaa |
|JAL address | 000011 | aaaaa | aaaaa | aaaaa | aaaaa | aaaaa |
|JALR rd rs | 000000 | sssss | 00000 | ddddd | hhhhh | aaaaa |
|JR rs | 000000 | sssss | 00000 | 00000 | hint | 001001 |
|JAL address | 000011 | aaaaa | aaaaa | aaaaa | aaaaa | aaaaa |


### Other (Yet)
|Instruction | op | rs | rt | rd | shamt | funct |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|Nop | 000000 | 00000 | 00000 | 00000 | 00000 | 000000 |



# Specification of Nikujaga Architecture

## Mnemonic -> Byte code  
R format ... op(6) rs(5) rt(5) rd(5) shamt(5) funct(6)  
I format ... op(6) rs(5) rt(5) address/immediate(16)  
J format ... op(6) address(26)  

!!! WILL BE CHANGED !!!

### Arithmetric & Logic (Yet)
|Instruction | op | rd | rs | rt | shamt | funct |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|ADD rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 100000 |
|ADDI rd, rs, immediate | 001000 | iiiii | sssss | ttttt | iiiii | iiiiii |
|SUB rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 100010 |
|MUL rd, rs, rt | 011100 | ddddd | sssss | ttttt | 00000 | 000010 |
|DIV rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00010 | 011010 |
|MOD rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00011 | 011010 |
|AND rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 100100 |
|ANDI rd, rs, immediate | 001100 | iiiii | sssss | ttttt | iiiii | iiiiii |
|OR rd, rs, rt | ****** | ddddd | sssss | ttttt | ***** | ****** |
|ORI rd, rs, immediate | 000000 | iiiii | sssss | ttttt | iiiii | iiiiii |
|SRA rd, rs, sb | 000000 | ddddd | 00000 | ttttt | bbbbb | 000011 |
|SRL rd, rs, sb | 000000 | ddddd | 00000 | ttttt | bbbbb | 000010 |
|SLA rd, rs, sb | 000000 | ddddd | 00000 | ttttt | bbbbb | ****** |
|SLL rd, rs, sb | 000000 | ddddd | 00000 | ttttt | bbbbb | ****** |

### Data Move (Yet)
|Instruction | op | rd | rs | rt | shamt | funct |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|LW rt offset(base) | 100000 | fffff | bbbbb | rt | fffff | ffffff |
|LB rt offset(base) | ****** | ***** | ***** | ***** | ****** | ****** |
|SW rt offset(base) | ****** | ***** | ***** | ***** | ****** | ****** |
|SB rt offset(base) | ****** | ***** | ***** | ***** | ****** | ****** |
|MOV ***** | ****** | ***** | ***** | ***** | ***** | ****** |


### Branch (Yet)
|Instruction | op | rd | rs | rt | shamt | funct |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|BC offset | 110010 | fffff | fffff | fffff | fffff | ffffff |
|BEQ rs rt offset | 000100 | fffff | sssss | ttttt | fffff | ffffff |
|BNE rs rt offset | 000101 | fffff | sssss | ttttt | fffff | ffffff |
|J address | 000010 | aaaaa | aaaaa | aaaaa | aaaaa | aaaaa |
|JAL address | 000011 | aaaaa | aaaaa | aaaaa | aaaaa | aaaaa |
|JALR rd rs | 000000 | ddddd | sssss | 00000 | hhhhh | aaaaa |
|JR rs | 000000 | 00000 | sssss | 00000 | hint | 001001 |
|JAL address | 000011 | aaaaa | aaaaa | aaaaa | aaaaa | aaaaa |


### Other (Yet)
|Instruction | op | rd | rs | rt | shamt | funct |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|Nop | 000000 | 00000 | 00000 | 00000 | 00000 | 000000 |


