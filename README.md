# COA_LAB-10

# Computer Architecture Lab

## Lab 10 – Implementation of Data Path

### Lab Description

The purpose of this lab was to understand the design and implementation of a single-cycle 32-bit RV32I processor datapath using Verilog HDL and Logisim-evolution. Different datapath components were designed and interconnected to understand instruction execution, data flow, arithmetic and logical operations, branching, immediate generation, and register operations. The designs were tested using Verilog testbenches and simulation results.

The tasks implemented in this lab were:

1. Design and Simulation of Individual Datapath Components
2. Design and Simulation of a Single-Cycle RV32I Datapath Using Verilog HDL
3. Implementation and Simulation of a 32-bit Datapath Using Logisim

### Task 1 – Design and Simulation of Individual Datapath Components

Individual components required for a single-cycle 32-bit RV32I datapath were designed using Verilog HDL. These components included a 32-bit ALU, branch comparator, 2-to-1 multiplexer, program counter register, 32×32 register file, immediate generator, write-back multiplexer, and instruction memory. Each module was tested independently using a Verilog testbench. Different input combinations were applied to verify arithmetic, logical, comparison, branching, immediate generation, and register operations. The functionality of each component was verified through simulation.

### Task 2 – Design and Simulation of a Single-Cycle RV32I Datapath Using Verilog HDL

A complete single-cycle 32-bit RV32I datapath was implemented by connecting the individual modules. The design included a program counter, PC+4 adder, PC selection multiplexer, instruction memory, register file, immediate generator, branch comparator, ALU, operand selection multiplexers, and write-back multiplexer. No control unit was implemented; all control signals were provided manually through the testbench. A test program containing different instructions was used to verify ADDI, ADD, SUB, BEQ, BNE, SLT, AND, OR, XOR, and JAL operations. The program counter updates and final register values were checked against the expected results.

### Task 3 – Implementation and Simulation of a 32-bit Datapath Using Logisim

The 32-bit RV32I datapath was also implemented and simulated using Logisim-evolution. Separate sub-circuits were created for individual datapath components and tested independently before connecting them into the complete datapath. An instruction ROM containing a 17-word test program was used, while control signals were supplied manually through input pins. Different instructions were executed to verify the functionality of the integrated circuit. The resulting program counter and register values were compared with the expected outputs to ensure correct operation.

### Software Used

- ModelSim
- Logisim

### Conclusion

This lab provided practical experience in designing and implementing a single-cycle 32-bit RV32I processor datapath using Verilog HDL and Logisim-evolution. It helped develop an understanding of individual datapath components and their integration, including the program counter, register file, ALU, immediate generator, branch comparator, instruction memory, and multiplexers. The implementation and simulation of different RISC-V instructions demonstrated how processor components work together to perform arithmetic, logical, branching, and data transfer operations.
