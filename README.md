# Sequential Logic & Memory Architecture | Nand2Tetris

Hierarchical design of clocked digital memory using Nand2Tetris Hardware Description Language (HDL), progressing from a single-bit storage element to a 64-word, 16-bit RAM unit.

## Overview

This project implements four interconnected memory components to demonstrate state retention, synchronous storage, address decoding and selective data writes. It builds larger memory units by composing smaller reusable chips.

## Implemented Components

| Component | Implementation | Capacity | Address width |
| --- | --- | --- | --- |
| [Bit](Bit.hdl) | Multiplexer and D flip-flop with feedback | 1 bit | — |
| [Register](Register.hdl) | 16 parallel Bit chips with a shared load signal | 16 bits | — |
| [RAM8](RAM8.hdl) | 8 registers with demultiplexed write control and multiplexed read output | 128 bits (16 bytes) | 3 bits |
| [RAM64](RAM64.hdl) | 8 RAM8 banks with hierarchical address selection | 1,024 bits (128 bytes) | 6 bits |

## Memory Architecture

```mermaid
flowchart TD
    A[RAM64: 64 words] -->|8 banks| B[RAM8: 8 words]
    B -->|8 registers| C[Register: 16 bits]
    C -->|16 storage elements| D[Bit: 1 bit]
    D --> E[Mux and DFF feedback]
```

### Bit and Register

The Bit chip uses a multiplexer to select either the new input or the stored value fed back from a D flip-flop. The Register chip replicates this storage element across all 16 input bits, using a common load control.

| Load | Next stored value |
| --- | --- |
| 0 | Previous stored value |
| 1 | Input value |

### RAM8

A three-bit address selects one of eight registers. A `DMux8Way` distributes the load signal to the selected register, and a `Mux8Way16` selects the corresponding 16-bit output. All other registers retain their values during a write.

### RAM64

Eight RAM8 banks form a 64-word memory. The six-bit address is divided into two groups:

- `address[3..5]`: selects the RAM8 bank through the write demultiplexer and read multiplexer.
- `address[0..2]`: selects a register within the bank.

The selected bank receives the write enable, while the output multiplexer routes its addressed word to the output bus.

## Engineering Highlights

- Sequential circuit design with clocked state retention and feedback.
- Hierarchical composition of reusable hardware modules.
- Shared load control for parallel 16-bit storage.
- Selective writes using address decoding and demultiplexing.
- Multiplexed 16-bit read paths and bank-based memory organization.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Nand2Tetris HDL | Digital chip definitions and interconnections |
| Nand2Tetris Hardware Simulator | Educational hardware simulation environment |
| Digital logic | Multiplexers, demultiplexers and flip-flops |

## Project Screenshots

Original screenshots included in the repository:

![Project screenshot 495](Screenshot%20%28495%29.png)

![Project screenshot 496](Screenshot%20%28496%29.png)

![Project screenshot 497](Screenshot%20%28497%29.png)

![Project screenshot 498](Screenshot%20%28498%29.png)

![Project screenshot 499](Screenshot%20%28499%29.png)

![Project screenshot 500](Screenshot%20%28500%29.png)

![Project screenshot 501](Screenshot%20%28501%29.png)

![Project screenshot 502](Screenshot%20%28502%29.png)

![Project screenshot 503](Screenshot%20%28503%29.png)

![Project screenshot 504](Screenshot%20%28504%29.png)

![Project screenshot 505](Screenshot%20%28505%29.png)

![Project screenshot 506](Screenshot%20%28506%29.png)

![Project screenshot 507](Screenshot%20%28507%29.png)

## Topics

`computer-architecture` `digital-logic` `sequential-logic` `nand2tetris` `hdl` `memory-architecture` `ram` `registers` `hardware-design` `flip-flops`

## Acknowledgments

Developed as part of the Nand2Tetris educational projects, based on *The Elements of Computing Systems* by Noam Nisan and Shimon Schocken. The original HDL templates and course materials are credited to [Nand2Tetris](https://www.nand2tetris.org/).

## Author

**Saloni Nathani**

- [GitHub](https://github.com/saloni-1919)
- [LinkedIn](https://www.linkedin.com/in/saloninathani)
- [Portfolio](https://saloni-1919.github.io/saloni-portfolio/)
