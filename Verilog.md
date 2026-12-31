## 1. What is *?

Before Verilog-2001, you had to manually list every single input inside the parentheses:
// Old way (error-prone)
always @(a or b or sel) begin
    if (sel)
        y = b;
    else
        y = a;
end

now, the asterisk (*) is a wildcard that tells the compiler/simulator:
​"Automatically re-run this block whenever any signal read inside it changes value.
