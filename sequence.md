# SVA(System Verilog Assertion) Sequence and variable delay  

The  expressions expand over more  than one clock cycle is called a sequence. Sequences are build over SystemVerilog boolean expressions. If an expression checks properly, then the sequence is to be matched. The expressions evaluate over a period of time that may involve one or more clock cycles.  
The simplest sequential behaviors are linear. A linear sequence is a finite list of SystemVerilog Boolean expressions in a linear order of increasing time. The sequence feature provides the capability to manipulate and build sequential behaviour.    
****
A property may involve checking of one or more sequential behaviors beginning at various times. An attempted evaluation of a sequence is a search for a match of the sequence beginning at a particular clock tick. To determine whether such a match exists, appropriate Boolean expressions are evaluated beginning at the particular clock tick and continuing at each successive clock tick until either a match is found or it is deduced that no match can exist.

**Syntax**   

     sequence <sequence_name>;
     <expression>;  
     endsequence     


![image](https://user-images.githubusercontent.com/110484152/194544442-58543caa-3e33-4554-ab50-5e5820a1dad1.png)     

                                                   Fig 1: SVA Sequence   

1.The sequence with timing relationship  
2.The sequence with a logical expression   
3.Multiple sequences  
4.The sequence with Formal Argument    

## **1.The Sequence with Timing Relationship**  

In SVA, clock cycle delays are represented by x “##” sign. For example, ##5 means 5 clock cycles.  

Syntax:     

      sequence seq_name;
      variable_1  ##<delay_value>  variable_2 ;
      endsequence  

code snippet:     

      sequence seqA;
      x ##5 y ;
      endsequence  

      property prop;
      @(posedge clk) seqA;
      endproperty
    
  
Below sequence checks for the signal “x” being high on a given positive edge of the clock. If the signal “x” is not high, then the sequence fails. If signal “x” is high on any given positive edge of the clock, the signal “y” should be high 5 clock cycles after that. If signal “y” is not asserted after 5 clock cycles, the assertion fails.  

## **2.The sequence with a logical expression**    

Syntax:  

      sequence seq_name;
      variable_1 <logical_operator> variable_2;
      endsequence  

code Snippet:  

      sequence seqB;
      x && y;
      endsequence  

      property prop;
      @(posedge clk) seqB;
      endproperty    

The above sequence, seqB checks that on every positive edge of the clock, both signals “X” and  “Y” are high, then assertion will pass. If one of the signals are low, the assertion will fail.  

## **3.Multiple sequences**  

Multiple  sequences are evaluating and checking two or more sequences using operators, delay, clock etc...  
Here, two sequences 'seqA' and 'seqB' are shown below:  

code snippet:  

      sequence seqA;
      x ##5 y ;
      endsequence  

 
      sequence seqB;
      x && y;
      endsequence  

  
      property prop;
      @(posedge clk) seqA |-> seqB;
      endproperty   

In seqA,  x ##5 y shows the timimg relationship between 'x' and 'y' having  five clock ticks.  
In seqB,  x && y shows logical relationship between 'x' and 'y' having logical AND operator.  
Inside property(prop), we use overlapped implication operator (|->)  to evaluate the two sequences.  
   
**Program**

      module seq1;
      bit clk, x, y;
      always #2 clk = ~clk;
     
      sequence seqA;
      x ##5 y ;
      endsequence
     
      sequence seqB;
      x && y;
      endsequence
 
      property prop;
      @(posedge clk) seqA |-> seqB;
      endproperty

      time_a: assert property(prop) $info("assertion passed"); else $error("assertion failed");

      initial begin
      $dumpfile("dump.vcd");
      $dumpvars;
       x =  0;
       y  = 0;
       #4 x = 1;
       y = 1;
       #6 x = 0;
       #6 y = 0;
       #10 x = 1;
       #20 y = 1;
       #20; $finish;
       end
       endmodule  
  
**output**  

![seq1](https://user-images.githubusercontent.com/110484152/194245495-d3b9270b-f38f-4d93-a1b3-6ac36c073f70.png)     

   
**Waveform**  

![seq wavwform](https://user-images.githubusercontent.com/110484152/194350814-14a2837a-2fba-4ce5-bdfb-c8607e67dab6.png)


**Explanation**    

In seqA, if x is high, then after 5 clock ticks , the y will be evaluated and it should be high.  
In seqB, if x  and y are both high ,then the seqB is evaluated .
Inside the property 'seqA |-> seqB ' which  indicates if seqA is true, the seqB will be evaluated at the same cycle using overlapped implication operator .If it is true, the assertion will be passed otherwise it fails.  

In concurrent assertions, the assertions  are evaluated  only at the clock posedge. And effect of input conditions only reflect at the next posedge.
The output shows that  in seqA,  x=1 at 30ns and after 5 clock cycles, y=1 at 50ns.In seqB,  both x and y are high after 50ns. The  assertions will be passed after 50ns to 62ns.  



## **4.The sequence with Formal Argument**  

Sequences can have formal arguments in order to make sequences reusable. 
Formal arguments are optional and can have default values.  
 

    module formal_argument;
    bit clk, q, r, en;
    always #2 clk = ~clk;
   
    sequence seq(en);
    (q | r) & en;
    endsequence
   
    property prop(en);
    @(posedge clk) seq(en);
    endproperty
    
    logical_exp: assert property(prop(en)) $info("assertion passed"); else $error("assertion failed");
    
    initial begin
    // $dumpfile("dump.vcd");
    // $dumpvars;
    q = 0;
    r = 0;
    #4 q = 1;
    #4 r = 1;
    #6 q = 0;
    #6 r = 0;
    en = 1;
    #10 q = 1;
    #20 r = 1;
    #20; $finish;
    end
    endmodule    

**Output**  

![formal](https://user-images.githubusercontent.com/110484152/194312442-793a5d24-8e3f-424e-ac26-11ca01b9bce8.png)    

**Waveform**  

![formal seq](https://user-images.githubusercontent.com/110484152/194351127-6d985b4a-cd0d-48bb-9b3b-1354d42de70a.png)


**Explanation**   

The formal argument in SV Assertions example is shown above. In this program inside sequence we use ' (q | r ) & (en) ' it means that either q or r and en is also high then only the assertion should be passed. Inside property, we  define the clock and  call the seq(en). Using the conditions inside  the
program, we should evaluate whether the assertions is passed or not.   

The output shows that after 20ns only 'en' signal is high and and  also after 34ns 'q' is high. So when both these conditions meet, then assertion should get passed. Here at 50ns 'r' is also high. Either 'q' or 'r' is sufficient for meet the condition inside the program.  

  
#  Variable Delay in sequence    

* static delay    

The static delay means that using ' ## ' operator  inside the the sequence. It is same as the sequence with  timing relationship.    

**Syntax**:  

variable_1  ##<value> variable_2;  

Example:  

a ##5 b;    

* Variable delay  

The variable delay works as loops. It is the main advantage over static delay. 
      

     module variable;
     bit clk,a,b;
     int parameter_delay;
     always #5 clk = ~clk;
    
     initial begin
     parameter_delay = 2;
     a=1; b = 0;
     #20 a=0; b = 1;
     #10 a=1;
     #15 a=0; b = 1;
     #10 a=1; b = 0;
     #15;
     $finish;
     end 
   
     sequence delay_sequence(variable_delay);
     int delay;
     (1,delay=variable_delay) ##0 first_match((1,delay=delay-1) [*0:$] ##0 delay <=0);
     endsequence
     
     a_1: assert property(@(posedge clk) a |-> delay_sequence(parameter_delay) |-> b)
     $info("assertion passed"); else $error("assertion failed");
     
     endmodule  

Explanation  

* The  above program shows the example of variable delay in assertions. Inside  the program we assign parameter delay as '2'. This parameter_delay is copied to variable_delay, the variable value will be decremented on each clk cycle and checks for the value of ‘delay’ equals to ‘0’ .
The sequence delay_sequence has a variable parameter_delay which is passed from the property. That is actually assigned to variable_delay, which is in turn assigned to the local variable delay.  

* '*0' is called an empty match. For example a[*0:$] |-> b means a [*0] or a [*1] or a [*2] .. a [$]  

* To avoid unexpected behaviours because of multiple matches or cause an assertion to never succeed because all threads of antecedent must be tested for property to succeed. The 'first_match' operator matches only the first of possibly multiple matches for an evaluation attempt and causes all the subsequent matches to be discarded.
     
**Output**

![variable1](https://user-images.githubusercontent.com/110484152/194517207-5efc6488-6fac-4875-9662-034517e5fd57.png)  

**Waveform**  

![image](https://user-images.githubusercontent.com/110484152/194513072-c15f0044-66af-42cb-bec4-f28a4c5315da.png)

**Explanation**  

The output shows that, inside  the program we assign parameter delay as '2'.  First we take a = 1 at  5ns,after 2 clock cycles at 15ns  b is  not high. So the assertion is failed. Between 15ns to 25ns, a and b are high and assertion is passed. Between 25ns to 35ns,the effect of input a is low, so it is not evaluated. In addition to, between 35ns to 55ns the assertion is passed.







  

  





  
 



  

  
 
 


 




 





  
 

  



