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

