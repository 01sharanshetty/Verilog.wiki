# Main Important Coding Styles of Verilog

## 1. Behavioral model (Algorithmic level)
## 2. Dataflow model
## 3. Gate level model (Structural level)


# ---------------------------------------------------------------------------------------------------





## 1. Behavioral model (Algorithmic level)
In Verilog, a behavioral model is a high-level description of a digital circuit that describes its function and behavior using a set of algorithms or equations. It is often used to create an initial design that can be refined and optimized at a later stage.
Behavioral models describe the function of a digital circuit without specifying the underlying hardware components or implementation details.

### For example:



module Mux_4to1(
   input [3:0] i,
   input [1:0] s,
   output reg o
);
 
always @(s or i)
begin
   case (s)
      2'b00 : o = i[0];
      2'b01 : o = i[1];
      2'b10 : o = i[2];
      2'b11 : o = i[3];
      default : o = 1'bx;
   endcase
end
endmodule




## 2. Dataflow model

The dataflow model in Verilog is a style of digital circuit modeling that describes how signals flow through a circuit. In the dataflow model, Verilog code is written using a set of equations that describe the logical relationships between inputs and outputs.

The designer specifies the behavior of the circuit in terms of the data flow, rather than the explicit sequence of operations that should be performed to generate the output.

### For example:






module Mux_4to1_df(
input [3:0] i,
input [1:0] s,
output o
);
 
assign o = (~s[1] & ~s[0] & i[0]) | (~s[1] & s[0] & i[1]) | (s[1] & ~s[0] & i[2]) | (s[1] & s[0] & i[3]);
endmodule


## 3. Gate level model (Structural level)


The gate-level model in Verilog is a low-level digital circuit modeling style that describes the circuit using a collection of logic gates and their interconnections. In this model, Verilog code is written as a netlist of gates that are interconnected to form the circuit.
In the gate-level model, each logic gate is specified by its functionality, such as AND, OR, NOT, and so on. 

### For example:



module Mux_4to1_gate(
input [3:0] i,
input [1:0] s,
output o
);
 
wire NS0, NS1;
wire Y0, Y1, Y2, Y3;
not N1(NS0, s[0]);
not N2(NS1, s[1]);
and A1(Y0, i[0], NS1, NS0);
and A2(Y1, i[1], NS1, s[0]);
and A3(Y2, i[2], s[1], NS0);
and A4(Y3, i[3], s[1], s[0]);
or O1(o, Y0, Y1, Y2, Y3);
endmodule



# Verilog code for different gates (Gate Level)

## NOT gate




### Code
module NOT_gate_level(output Y, input A);
    not (Y, A);
endmodule

## AND gate
### Code
module AND_2(output Y, input A, B);
and(Y, A, B); 
endmodule
## OR gate
### Code
module OR_2_gate_level(output Y, input A, B);
or(Y, A, B); 
endmodule

## NAND gate
### Code
module NAND_2_gate_level(output Y, input A, B);
wire Yd;
and(Yd, A, B);
not(Y, Yd);
endmodule

## NOR gate
### code
module NOR_2_gate_level(output Y, input A, B);
   nor(Y, A, B); 
endmodule

## XOR gate
### Code
module XOR_2_gate_level(output Y, input A, B);
xor (Y, A, B); 
endmodule

## XNOR gate
### Code
module XNOR_2(output Y, input A, B);
xnor(Y, A, B);
endmodule


# Verilog code for different adders and subtractors
## Half adder (Data flow model)
### Code
module Half_adder(output S, C, input X, Y);
assign S = X ^ Y;
assign C = X & Y;
endmodule

## Full adder (Behavioral model)
### Code
`timescale 1ns / 1ps
module full_adder( A, B, Cin, S, Cout);

input wire A, B, Cin;
output reg S, Cout;

always @(A or B or Cin)
begin
 if(A==0 && B==0 && Cin==0)
  begin
   S=0;
   Cout=0;
  end

 else if(A==0 && B==0 && Cin==1)
  begin
   S=1;
   Cout=0;
  end

 else if(A==0 && B==1 && Cin==0)
  begin
   S=1;
   Cout=0;
  end

 else if(A==0 && B==1 && Cin==1)
  begin
   S=0;
   Cout=1;
  end

 else if(A==1 && B==0 && Cin==0)
  begin
   S=1;
   Cout=0;
  end

 else if(A==1 && B==0 && Cin==1)
  begin
   S=0;
   Cout=1;
  end

 else if(A==1 && B==1 && Cin==0)
  begin
   S=0;
   Cout=1;
  end

 else if(A==1 && B==1 && Cin==1)
  begin
   S=1;
   Cout=1;
  end

end

endmodule

## Half subtractor (Data flow model)
### Code
module Half_Subtractor_2(output D, B, input X, Y);
assign D = X ^ Y;
assign B = ~X & Y;
endmodule

## Full subtractor (Data flow model)
### Code
module Full_Subtractor_3(output D, B, input X, Y, Z);
assign D = X ^ Y ^ Z;
assign B = ~X & (Y^Z) | Y & Z;
endmodule


# Verilog code for different flipflops 

## SR flipflop (Gate Level)

### Code
module srff_gate(q, qbar, s, r, clk);

input s,r,clk; 
output q, qbar;

wire nand1_out; // output of nand1 
wire nand2_out; // output of nand2 

nand (nand1_out,clk,s); 
nand (nand2_out,clk,r); 
nand (q,nand1_out,qbar);
nand (qbar,nand2_out,q);

endmodule

## D flipflop (Behavioral model)

### Code
module dff_behavioral(d,clk,clear,q,qbar); 
input d, clk, clear; 
output reg q, qbar; 
always@(posedge clk) 
begin
if(clear== 1)
q <= 0;
qbar <= 1;
else 
q <= d; 
qbar = !d; 
end 
endmodule

## JK flipflop (Gate level)

### Code
module jkff_gate(q,qbar,clk,j,k);

input j,k,clk;
output q,qbar;

wire nand1_out; // output from nand1
wire nand2_out; // output from nand2

nand(nand1_out, j,clk,qbar);
nand(nand2_out, k,clk,q);
nand(q,qbar,nand1_out);
nand(qbar,q,nand2_out);

endmodule



# Verilog code for different multiplexers (Gate Level)

## 2:1 multiplexer (Data flow model)
### Code
module m21(D0, D1, S, Y);

output Y;
input D0, D1, S;

assign Y=(S)?D1:D0;

endmodule


## 4:1 multiplexer (Data flow model)

### Code
module m41 ( input a, 
input b, 
input c, 
input d, 
input s0, s1,
output out); 

 assign out = s1 ? (s0 ? d : c) : (s0 ? b : a); 

endmodule

## 8:1 multiplexer (Data flow model)

### Code
module m81(output out, input D0, D1, D2, D3, D4, D5, D6, D7, S0, S1, S2);
assign S1bar=~S1;
assign S0bar=~S0;
assign S2bar=~S2;
assign out = (D0 & S2bar & S1bar & S0bar) | (D1 & S2bar & S1bar & S0) | (D2 & S2bar & S1 & S0bar) + (D3 & S2bar & S1 & S0) + (D4 & S2 & S1bar & S0bar) + (D5 & S2 & S1bar & S0) + (D6 & S2 & S1 & S0bar) + (D7 & S2 & S1 & S0);
endmodule