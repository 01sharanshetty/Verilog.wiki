## Gate level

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