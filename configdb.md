# **UVM_CONFIG** 

**1.how can we set 4 values of data using uvm_config_db?**  

We can set 4 values using set and get method in uvm_config_db.   

Example:    
![image](https://user-images.githubusercontent.com/110484152/206482765-d5a5859d-9a84-4f3a-bead-d68a2fe11597.png)


In module top.v, system verilog interface instance is created and connected to DUT.

This interface is then set as a virtual interface in the configuration database.

module top;
  //instantiate interface
   video_if vif;

  //instantiate DUT 
   video_proc DUT(vif);

  initial begin
   uvm_config_db #(virtual video_if)::set (null,"*","video_if",vif)
   run_test();
  end

endmodule
 