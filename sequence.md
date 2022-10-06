# SVA Sequence and variable delay  

The  expressions expand over more  than one clock cycle is called a sequence. Sequences are build over SystemVerilog boolean expressions. If an expression checks properly, then the sequence is to be matched. The expressions evaluate over a period of time that may involve one or more clock cycles.  
The simplest sequential behaviors are linear. A linear sequence is a finite list of SystemVerilog Boolean expressions in a linear order of increasing time. The sequence feature provides the capability to manipulate and build sequential behaviour.    
****
A property may involve checking of one or more sequential behaviors beginning at various times. An attempted evaluation of a sequence is a search for a match of the sequence beginning at a particular clock tick. To determine whether such a match exists, appropriate Boolean expressions are evaluated beginning at the particular clock tick and continuing at each successive clock tick until either a match is found or it is deduced that no match can exist.

**Syntax**   

     sequence <sequence_name>;
     <expression>;  
     endsequence   

1.The sequence with timing relationship  
2.The sequence with a logical expression  
3.The sequence with a formal argument  
4.Multiple sequences  
 

  



