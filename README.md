COA_LAB-10
Computer Architecture Lab
Lab 10 – Implementation of Data Path
Lab Description
The purpose of this lab was to understand the design and implementation of a single-cycle 32-bit RISC-V (RV32I) processor datapath using Verilog HDL and Logisim. The lab focused on implementing and integrating the essential datapath components required for instruction execution, including the program counter, register file, ALU, immediate generator, branch comparator, multiplexers, instruction memory, and write-back unit. The design was tested using Verilog testbenches to verify individual modules and the complete datapath.

The tasks implemented in this lab were:
1. Design and Simulation of Individual Datapath Components
2. Implementation and Verification of a Single-Cycle RV32I Datapath
3. Implementation and Simulation of the Datapath Using Logisim
Task 1 – Design and Simulation of Individual Datapath Components
Individual modules required for the single-cycle RV32I datapath were designed using Verilog HDL. These included the 32-bit ALU, branch comparator, 2-to-1 multiplexer, program counter register, 32×32 register file, immediate generator, write-back multiplexer, and instruction memory. Each module was tested independently using a Verilog testbench to verify its functionality. Arithmetic, logical, comparison, branching, immediate generation, and register operations were checked through different input combinations.
Task 2 – Implementation and Verification of a Single-Cycle RV32I Datapath
The individual modules were interconnected to implement a complete single-cycle 32-bit RV32I datapath. The design included the PC register, PC+4 adder, PC selection multiplexer, instruction memory, register file, immediate generator, branch comparator, ALU, operand selection multiplexers, and write-back multiplexer. No control unit was implemented; instead, all control signals were supplied manually through the testbench. A 17-word instruction program was used to test instructions such as ADDI, ADD, SUB, BEQ, BNE, SLT, AND, OR, XOR, and JAL. Register values and program counter updates were verified against expected results.
Task 3 – Implementation and Simulation of the Datapath Using Logisim
The 32-bit RV32I datapath was also implemented using Logisim. Separate sub-circuits were created for individual datapath components and tested independently before integrating them into the complete processor datapath. An instruction ROM containing a 17-word test program was used, while control signals were provided manually through input pins. The integrated circuit was tested using different instructions, and the resulting program counter and register values were compared with the expected outputs to verify correct functionality.
Software Used
- ModelSim
- Logisim-evolution
- Verilog HDL
Conclusion
This lab provided practical experience in designing and implementing a single-cycle 32-bit RV32I processor datapath using Verilog HDL and Logisim-evolution. It developed an understanding of the interaction between essential processor components, including the program counter, register file, ALU, immediate generator, branch comparator, instruction memory, and multiplexers. Individual modules and the integrated datapath were verified through simulation using different RISC-V instructions. The lab demonstrated how these components work together to execute instructions and manage data flow within a processor.
