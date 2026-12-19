# Swapping_3_numbers_UG
## Experiment: Write and Simulate Swapping of Three Numbers using Verilog HDL and Verify with Testbench

## Aim

To write, simulate, and verify the swapping of three numbers using Verilog HDL and validate the functionality using a testbench in Xilinx Vivado.

## Apparatus Required

* Xilinx Vivado Design Suite
* Computer System (Windows/Linux)
* Verilog HDL Simulator (Integrated in Vivado)

## Procedure

1. Open Xilinx Vivado and create a new RTL project.
2. Create a Verilog source file named **swap3.v**.
3. Write the Verilog HDL code for swapping three numbers.
4. Save the design file.
5. Create a testbench file named **swap3_tb.v**.
6. Apply different input values through the testbench.
7. Run **Behavioral Simulation**.
8. Observe the waveform and verify whether the values are swapped correctly.
9. Record the simulation results.

## Verilog HDL Code

```
module swap_three (
    input wire clk,
    input wire [7:0] a_in, b_in, c_in,
    output reg [7:0] a_out, b_out, c_out
);
    always @(posedge clk) begin
        a_out <= c_in;
        b_out <= a_in;
        c_out <= b_in;
    end
endmodule

```

## Testbench Code

```
`timescale 1ns / 1ps

module tb_swap_three;
    reg clk;
    reg [7:0] a_in, b_in, c_in;
    wire [7:0] a_out, b_out, c_out;

    swap_three uut (
        .clk(clk),
        .a_in(a_in),
        .b_in(b_in),
        .c_in(c_in),
        .a_out(a_out),
        .b_out(b_out),
        .c_out(c_out)
    );

    initial clk = 0;
    always #5 clk = ~clk;

    initial begin
        $monitor("Time=%0t | In: a=%0d b=%0d c=%0d | Out: a=%0d b=%0d c=%0d", 
                 $time, a_in, b_in, c_in, a_out, b_out, c_out);

        a_in = 8'd10; b_in = 8'd20; c_in = 8'd30; #10;
        a_in = 8'd5;  b_in = 8'd15; c_in = 8'd25; #10;
        a_in = 8'd1;  b_in = 8'd2;  c_in = 8'd3;  #10;

        $finish;
    end
endmodule

```

## Expected Output
<img width="1582" height="930" alt="image" src="https://github.com/user-attachments/assets/315a2023-9c20-497d-ba7c-3d9e069877af" />

## Result

The swapping operation is successfully simulated using Verilog HDL.

## Conclusion

Thus, the Verilog HDL program for swapping three numbers was implemented and simulated successfully using Xilinx Vivado. The output waveform and simulation results verified the correct cyclic swapping of the three numbers using the testbench.
