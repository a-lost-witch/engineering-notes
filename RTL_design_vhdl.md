### 1. What is port?
In electrical circuit theory, a port is a pair of terminals connecting an electrical network or circuit to an external circuit, as a point of entry or exit for electrical energy. A port consists of two nodes (terminals) connected to an outside circuit. The ports are points where input signals are applied or output signals taken.

### 2. What is STD_LOGIC_VECTOR in vhdl?
The std_logic_vector type is used for arrays of std_logic variables and signals. e.g. a 2*4 decoder can have a STD_LOGIC_VECTOR(1 downto 0) instead of separate input ports.

### 3. What is STD_LOGIC_VECTOR vs bit_Vector?

### 4. What does direct bit string mean?
A direct bit string means you write the bits directly in the code, instead of taking them from an input port.

Example of a direct bit string:
```
SLL_OUT <= "10110110" sll 2;
```
Here, "10110110" is the direct bit string

### 5. Explain sll vs sla.

### 6. Can flip flops be level triggered?
Level triggered flip-flop are basically latches. Level-triggered flip-flops respond to the input signals as long as the clock signal remains at the triggering level (either HIGH or LOW). This is different from edge triggering, where the flip-flop responds only at the moment of a clock transition (rising or falling edge). Suppose we have a D flip-flop that is level-triggered HIGH:

When the clock (CLK) is HIGH, the output Q follows the input D.
When the clock goes LOW, the output Q holds its last value, regardless of changes in D.

| CLK | D | Q (Output) |
|:---:|:-:|:----------:|
|  0  | 1 |     Q      |
|  1  | 1 |     1      |
|  1  | 0 |     0      |
|  0  | 0 |     Q      |

### 7. What are constraint files in Vivado?
In Vivado, a constraint file is a file that tells Vivado how your VHDL etc design should be connected to the real FPGA hardware.

### 8. What is behavioral modeling?
Here everything has to be described, cause it's a stupid baby e.g in adder, if input A = 0, B= 1, output is 1, else... no logic needed, aka no need to tell the code that XOR gate etc needed

### 9. What is sensitivity?
A sensitivity list tells the simulator WHEN to execute a process. Code prioritizes signals according to sensitivity.

### 9. What is generic?
A Generic is a parameter that lets you configure a design without changing its internal code.
For e.g: In
Generic (
    N : positive := 4
);
If no other value is specified when creating an instance of the circuit, 4 will be taken as the default value. The value can be overriden by testbench (not force clock or force constant tho)

### 10. What is process?
A process in VHDL is the basic construct for describing behavior that executes sequentially, inside an architecture that is otherwise concurrent. Everything in an architecture body (concurrent signal assignments, component instances) runs in parallel. But many things are easier to express as step-by-step logic: if/else, case, loops, and so on. Those sequential statements are only allowed inside a process (or a subprogram). The process itself is a concurrent statement, so multiple processes run in parallel with each other, while the statements inside each one execute in order.

The signals inside the sensitivity list determine when the process executes. e.g. in
```process (EN, I0, I1, I2, I3, I4, I5, I6, I7, S2, S1, S0)```,
output changes if any of these inputs mentioned within brackets change, i.e. any change in signal means process will execute.

### 11. What is entity?
It declares input and output.

### 12. What is sensitivity?
A process executes whenever a signal in its sensitivity list changes.
