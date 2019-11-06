# Specification of NIKUJAGA 2nd Architecture

## Mnemonic -> Byte code  
R format ... op(6) rs(5) rt(5) rd(5) shamt(5) funct(6)  
I format ... op(6) rs(5) rt(5) address/immediate(16)  
J format ... op(6) address(26)  

rs ... left source operand  
rt ... right source operand  
rd ... target operand  

\# ... unimplemented

### Arithmetric & Logic
| Instruction | op | rd | rs | rt | shamt | funct | pseudo code |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| ADD rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 100000 | rd <- rs + rt |
| ADDI rd, rs, immediate | 001000 | ddddd | sssss | mmmmm | mmmmm | mmmmmm | rd <- rs + immediate |
| SUB rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 100010 | rd <- rs - rt |
| MUL rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00010 | 011000 | rd <- rs * rt |
| #DIV10 rd, rs, rt | 000000 | ddddd | sssss | 01010 | 00010 | 011010 | rd <- rs / 10 |
| SLT rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 101010 | if rs < rt then rd <- 1 else rd <- 0 |
| AND rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 100100 | rd <- rs AND rt |
| ANDI rd, rs, immediate | 001100 | ddddd | sssss | mmmmm | mmmmm | mmmmmm | rd <- rs AND immediate |
| OR rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 100101 | rd <- rs OR rt |
| ORI rd, rs, immediate | 001101 | ddddd | sssss | mmmmm | mmmmm | mmmmmm | rd <- rs OR immediate |
| NOR rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 100111 | rd <- rs NOR rt |
| XOR rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 100110 | rd <- rs XOR rt |
| XORI rd, rs, immediate | 001110 | ddddd | sssss | mmmmm | mmmmm | mmmmmm | rd <- rs XOR immediate |
| SRAI rd, rs, immediate | 000000 | ddddd | sssss | 00000 | mmmmm | 000011 | rd <- rs >>> immediate |
| SRLI rd, rs, immediate | 000000 | ddddd | sssss | 00000 | mmmmm | 000010 | rd <- rs >> immediate |
| SLLI rd, rs, immediate | 000000 | ddddd | sssss | 00000 | mmmmm | 000000 | rd <- rs << immediate |
| SRA rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 000111 | rd <- rs >>> rt[4:0] |
| SRL rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 000110 | rd <- rs >> rt[4:0] |
| SLL rd, rs, rt | 000000 | ddddd | sssss | ttttt | 00000 | 000100 | rd <- rs << rt[4:0] |
| #ITOF rd, rs | 000000 | ddddd | sssss | 00000 | 00000 | 001100 | *rd <- itof(rs) |

// m -> immediate  
// * rd is floating point register

### Arithmetric (Float)
| Instruction | op | rd | rs | rt | shamt | funct | pseudo code |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| FADD rd, rs, rt | 010001 | ddddd | sssss | ttttt | 00000 | 000000 | rd <- rs +. rt |
| FSUB rd, rs, rt | 010001 | ddddd | sssss | ttttt | 00000 | 000001 | rd <- rs -. rt |
| FMUL rd, rs, rt | 010001 | ddddd | sssss | ttttt | 00000 | 000010 | rd <- rs *. rt |
| FDIV rd, rs, rt | 010001 | ddddd | sssss | ttttt | 00000 | 000011 | rd <- rs /. rt |
| SQRT rd, rs | 010001 | ddddd | sssss | 00000 | 00000 | 000100 | rd <- sqrt(rs) |
| #SIN rd, rs | 010001 | ddddd | sssss | 00000 | 00000 | 000101 | rd <- sin(rs) |
| #COS rd, rs | 010001 | ddddd | sssss | 00000 | 00000 | 000110 | rd <- cos(rs) |
| #ATAN rd, rs | 010001 | ddddd | sssss | 00000 | 00000 | 000111 | rd <- atan(rs) |
| SLTF rd, rs, rt | 010001 | ddddd | sssss | ttttt | 00000 | 001000 | *rd[0] <- rs < rt |
| FNEG rd, rs | 010001 | ddddd | sssss | 00000 | 00000 | 001001 | rd <- -rs |
| #FABS rd, rs | 010001 | ddddd | sssss | 00000 | 00000 | 001010 | rd <- abs(rs) |
| #FLOOR rd, rs | 010001 | ddddd | sssss | 00000 | 00000 | 001011 | rd <- floor(rs) |
| #FTOI rd, rs | 010001 | ddddd | sssss | 00000 | 00000 | 001100 | *rd <- ftoi(rs) |

// * rd is general register

### Data Move
| Instruction | op | rd | rs | rt | shamt | funct | pseudo code |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| LW rd, offset(base) | 100011 | ddddd | bbbbb | fffff | fffff | ffffff | rd <- M[base + offset] |
| LB rd, offset(base) | 100000 | ddddd | bbbbb | fffff | fffff | ffffff | * |
| SW rt, offset(base) | 101011 | ttttt | bbbbb | fffff | fffff | ffffff | M[base + offset] <- rt |
| SB rt, offset(base) | 101000 | ttttt | bbbbb | fffff | fffff | ffffff | * |
| *MOV rd, rs| 000000 | ddddd | sssss | 00000 | 00000 | 100000 | rd <- rs |

// b -> base  
// f -> offset  
// * -> syntax sugar  

### Data Move (Float)
| Instruction | op | rd | rs | rt | shamt | funct | pseudo code |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| LF rd, offset(base) | 110001 | ddddd | bbbbb | fffff | fffff | ffffff | rd <- M[base + offset] |
| SF rt, offset(base) | 111001 | ttttt | bbbbb | fffff | fffff | ffffff | M[base + offset] <- rt |
| MOVF rd, rs | 010001 | ddddd | sssss | 00000 | 00000 | 111111 | rd <- rs |

### Branch
|Instruction | op | rd | rs | rt | shamt | funct | pseudo code |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| BC offset | 110010 | fffff | fffff | fffff | fffff | ffffff | pc <- pc + (offset << 2) |
| BEQ rs rt offset | 000100 | sssss | ttttt | fffff | fffff | ffffff | if rs == rt then pc <- pc + (offset << 2) else pc <- pc + 4 |
| BNE rs rt offset | 000101 | sssss | ttttt | fffff | fffff | ffffff | if rs != rt then pc <- pc + (offset << 2) else pc <- pc + 4 |
| J address | 000010 | aaaaa | aaaaa | aaaaa | aaaaa | aaaaaa | pc <- (address << 2) |
| JR rs | 000000 | 00000 | sssss | 00000 | hhhhh | 001001 | pc <- rs |
| JAL address | 000011 | aaaaa | aaaaa | aaaaa | aaaaa | aaaaaa | r31 <- pc + 4; pc <- (address << 2) |
| JALR rd rs | 000000 | ddddd | sssss | 00000 | hhhhh | 001001 | rd <- pc + 4; pc <- rs |


// a -> address  
// h -> hint (to be ignored)  

### In/Out
| Instruction | op | rd | rs | rt | shamt | funct | pseudo code |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| INB rd | 111111 | ddddd | 00000 | 00000 | 00000 | 000000 | rd <- in(byte) |
| IN rd | 111111 | ddddd | 00000 | 00000 | 00011 | 000000 | rd <- in(word) |
| OUTB rs | 111111 | 00000 | sssss | 00000 | 00000 | 000001 | out(byte) <- rs |
| OUT rs | 111111 | 00000 | sssss | 00000 | 00011 | 000001 | out(word) <- rs |

### In/Out (Float)
| Instruction | op | rd | rs | rt | shamt | funct | pseudo code |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| INF rd | 111111 | ddddd | 00000 | 00000 | 00011 | 000010 | rd <- in(byte) |
| OUTF rs | 111111 | 00000 | sssss | 00000 | 00011 | 000011 | out(byte) <- rs |

### Other
| Instruction | op | rd | rs | rt | shamt | funct | pseudo code |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| NOP | 000000 | 00000 | 00000 | 00000 | 00000 | 000000 | do nothing |

## funct field list (opcode = 000000)
| Instruction | funct |
|:-:|:-:|
| NOP | 000000 |
| SLLI | 000000 |
| SRLI | 000010 |
| SRAI | 000011 |
| SLL | 000100 |
| SRL | 000110 |
| SRA | 000111 |
| JR | 001001 |
| JALR | 001001 |
| #ITOF | 001100 |
| MUL | 011000 |
| #DIV10 | 011010 |
| ADD | 100000 |
| *MOV | 100000 |
| SUB | 100010 |
| AND | 100100 |
| OR | 100101 |
| XOR | 100110 |
| NOR | 100111 |
| SLT | 101010 |

## funct field list (opcode = 010001)
| Instruction | funct |
|:-:|:-:|
| FADD | 000000 |
| FSUB | 000001 |
| FMUL | 000010 |
| FDIV | 000011 |
| SQRT | 000100 |
| #SIN | 000101 |
| #COS | 000110 |
| #ATAN | 000111 |
| SLTF | 001000 |
| FNEG | 001001 |
| #FABS | 001010 |
| #FLOOR | 001011 |
| #FTOI | 001100 |
| MOVF | 111111 |

### Opcode list
| Instruction | opcode | format |
|:-:|:-:|:-:|
| J | 000010 | J |
| JAL | 000011 | J |
| BEQ | 000100 | I |
| BNE | 000101 | I |
| ADDI | 001000 | I |
| ANDI | 001100 | I |
| ORI | 001101 | I |
| XORI | 001110 | I |
| LB | 100000 | I |
| LW | 100011 | I |
| SB | 101000 | I |
| SW | 101011 | I |
| LF | 110001 | J |
| BC | 110010 | J |
| SF | 111001 | J |
| IN | 111111 | R |
| OUT | 111111 | R |