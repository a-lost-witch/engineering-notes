# 1. What is uvm?
UVM stands for Universal Verification Methodology. it is a Verification methodology and class library built in system verilog. it helps automate testbench

# 2. what is assertion based verification?
Assertion-Based Verification (ABV) is a verification technique in VLSI where we write specific rules about how a digital circuit is supposed to behave and check whether the design follows those rules.

E.g. Whenever reset is active, the output must be zero.
```
assert property (
    reset |-> (Q == 0)
);
```
