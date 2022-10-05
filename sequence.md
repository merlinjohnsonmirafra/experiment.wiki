# SVA Sequence and variable delay  

The  expressions expand over more  than one clock cycle is called a sequence. Sequences are build over SystemVerilog boolean expressions. If an expression checks properly, then the sequence is to be matched. The expressions evaluate over a period of time that may involve one or more clock cycles.
The sequence feature provides the capability to manipulate and build sequential behaviour.
The property checks for one or more SystemVerilog sequences. The evaluation of sequence involves a search for a match of the sequence beginning at a particular clock tick.
The clock cycle delay is specified using ## from the end of the first sequence till the start of the second sequence.
If a clocking event is not specified, then clocking will be inferred from the property from where it is called.
A sequence can be declared in the interface, clocking block and  module .  

**Syntax**   

     sequence <sequence_name>;  
     <expression>;  
     endsequence   

1.The sequence with timing relationship  
2.The sequence with a logical expression  
3.The sequence with a formal argument  
4.Multiple sequences  



