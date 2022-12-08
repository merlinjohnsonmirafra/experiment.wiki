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

Local properties are defined in a config class that is extended from uvm_object 

class video_cfg extends uvm_object;
   `uvm_object_utils(video_cfg)
   virtual video_if vif;
   int num_ip_chan;
   int num_op_chan;
   ... 
endclass

In test, virtual interface is retrieved from the configuration database and stored into the video_cfg object along with other local properties

video_cfg object is then stored into configuration database that is made visible to lower level components

class basic_test extends uvm_test;
   ...
   video_env env_h;
   video_cfg cfg_h;
   ... 
endclass

function void basic_test::build_phase(uvm_phase phase)
   ...
   //create object for video_cfg
     cfg_h = video_cfg::type_id::create("cfg_h",this);
	
   //get virtual interface
      if (!uvm_config_db #(virtual video_if)::get (this,"","video_if",cfg_h.vif))
     `uvm_fatal(get_type_name(),"Failed to get virtual interface in test")

   //assign values to num_ip_chan and num_op_chan
    cfg_h.num_ip_chan = 4;
    cfg_h.num_op_chan = 2;

   //set database of video_cfg class type
     uvm_config_db #(video_cfg)::set (this,"env_h.agt*","video_cfg",cfg_h)
     ...
     env_h = video_env::type_id::create("env_h",this);
     ...
endfunction
 