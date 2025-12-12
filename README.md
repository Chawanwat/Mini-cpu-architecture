# Mini-cpu-architecture
Mini CPU designed using digital logic A simple custom CPU featuring registers, ALU, control unit, ROM/RAM, and basic instruction set, designed and simulated for educational purposes.

#How to install Digital Program [Digital](https://github.com/hneemann/Digital).

## Instruction Format

Each instruction is **14 bits** wide and divided as follows:

| Bits | Description |
|-----:|------------|
| 13–8 | Opcode (6 bits) |
| 7–0  | Operand (8 bits) |

## Instruction Set Architecture (ISA)

| Opcode | Instruction | Description |
|------:|------------|------------|
| 000000 | NOPE | Do nothing and proceed to the next instruction |
| 000001 | accA ← Operand | Store 8-bit operand into accA |
| 000010 | accB ← Operand | Store 8-bit operand into accB |
| 000011 | accA ← accB | Copy value from accB to accA |
| 000100 | accB ← accA | Copy value from accA to accB |
| 000101 | regC ← accA | Copy value from accA to regC |
| 000110 | accA ← regC | Copy value from regC to accA |
| 000111 | regD ← accA | Copy value from accA to regD |
| 001000 | accA ← regD | Copy value from regD to accA |
| 001001 | regC ← M | Store input M into regC |
| 001010 | regC ← N | Store input N into regC |
| 001011 | regD ← M | Store input M into regD |
| 001100 | regD ← N | Store input N into regD |
| 001101 | regC ← M<br>regD ← N | Load M into regC and N into regD |
| 001110 | accA ← regC<br>accB ← regD | Load regC into accA and regD into accB |
| 001111 | accA ← pRAM[Operand] | Load 8 LSBs from pRAM at address Operand into accA |
| 010000 | accA ← rRAM[Operand] | Load value from rRAM at address Operand into accA |
| 010001 | rRAM[Operand] ← accA | Store accA into rRAM at address Operand |
| 010010 | JMP Operand | Unconditional jump |
| 010011 | JMP Operand if EQ | Jump if equal flag = 1 |
| 010100 | JMP Operand if GR | Jump if greater flag = 1 |
| 010101 | JMP Operand if LE | Jump if lesser flag = 1 |
| 010110 | JMP Operand if EQ or GR | Jump if equal or greater flag = 1 |
| 010111 | JMP Operand if EQ or LE | Jump if equal or lesser flag = 1 |

### Arithmetic & Logic Instructions

| Opcode | Instruction | Description |
|------:|------------|------------|
| 100000 | accA ← accA + accB | Addition (2’s complement, ignore overflow) |
| 100001 | accA ← accA − accB | Subtraction (2’s complement, ignore overflow) |
| 100010 | accA ← accA × accB | Multiply accA[3:0] × accB[3:0] (unsigned) |
| 100011 | accA ← accA ÷ accB | Unsigned division |
| 100100 | accA ← accA % accB | Unsigned modulo |
| 100101 | accA ← accA ^ accB | accA[2:0] raised to accB[2:0] |
| 101000 | accA ← NOT(accA) | Bitwise NOT |
| 101001 | accA ← accA AND accB | Bitwise AND |
| 101010 | accA ← accA OR accB | Bitwise OR |
| 101011 | accA ← accA XOR accB | Bitwise XOR |
| 101100 | accA ← accA << accB | Logical left shift (≤ 7 bits) |
| 101101 | accA ← accA <<< accB | Rotate left (≤ 7 bits) |
| 101110 | accA ← accA >> accB | Logical right shift (≤ 7 bits) |
| 101111 | accA ← accA >>> accB | Rotate right (≤ 7 bits) |

### Comparison & Special Instructions

| Opcode | Instruction | Description |
|------:|------------|------------|
| 110000 | accA CMP accB | Compare accA and accB (2’s complement)<br>EQ = 1 if equal<br>GR = 1 if greater<br>LE = 1 if lesser |
| 110001 | isPrime(accA) | Set EQ flag if accA is prime (unsigned) |
| 110010 | accB \| accA | Set EQ flag if accA divisible by accB |
| 110011 | rRAM[0x0E:0x0F] ← LCM(m, n) | Compute LCM of values from rRAM indexed by operand[7:4] and operand[3:0] |
| 110100 | rRAM[0x0A:0x0B] ← FAC(accA[2:0]) | Compute factorial of accA[2:0] (0–7) |
| 110101 | rRAM[0x09] ← max(pRAM[accA:accB]) | Find max value in pRAM range accA to accB |
| 111111 | STOP | Halt execution and wait for result signal |
