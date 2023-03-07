

## 2:1 multiplexer (Data flow model)

    module m2_1(D0, D1, S, Y);
    output Y;
    input D0, D1, S;
    assign Y=(S)?D1:D0;
    endmodule


## 4:1 multiplexer (Data flow model)


    module m4_1 ( input a,input b, input c, input d, input s0, s1,output out); 
    assign out = s1 ? (s0 ? d : c) : (s0 ? b : a); 
    endmodule

## 8:1 multiplexer (Data flow model)


    module m8_1(output out, input D0, D1, D2, D3, D4, D5, D6, D7, S0, S1, S2);
    assign S1bar=~S1;
    assign S0bar=~S0;
    assign S2bar=~S2;
    assign out = (D0 & S2bar & S1bar & S0bar) | (D1 & S2bar & S1bar & S0) | (D2 & S2bar & S1 & S0bar) + (D3 & S2bar & S1 & S0) + (D4 & S2 &    S1bar & S0bar) + (D5 & S2 & S1bar & S0) + (D6 & S2 & S1 & S0bar) + (D7 & S2 & S1 & S0);
    endmodule