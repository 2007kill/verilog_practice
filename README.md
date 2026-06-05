# verilog_practice
//design code//
module and_gate(
    input A,
    input B,
    output Y
);

assign Y = A & B;

endmodule

//test bench//
`timescale 1ns/1ps

module and_gate_tb;

reg A, B;
wire Y;

// Instantiate the AND gate
and_gate uut (
    .A(A),
    .B(B),
    .Y(Y)
);

initial begin
    $dumpfile("and_gate.vcd");
    $dumpvars(0, and_gate_tb);

    // Apply test vectors
    A = 0; B = 0; #10;
    A = 0; B = 1; #10;
    A = 1; B = 0; #10;
    A = 1; B = 1; #10;

    $finish;
end

initial begin
    $monitor("Time=%0t A=%b B=%b Y=%b", $time, A, B, Y);
end

endmodule

