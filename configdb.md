# **UVM_CONFIG** 

**1.How can we set 2 values of data using one uvm_config_db?**     

Configuration values are set in the uvm_config_db class using the set() method and retrieved using the get() method. uvm_config_db is a parameterized class that is parameterized with the data type of object that is being set or get.  

![Untitled](https://user-images.githubusercontent.com/110484152/206513806-2fcddbdc-56f2-41ab-be9a-3b4dd2c1383c.jpg)  
                                                  
                                                  Fig 1: uvm_config example  


CODE  
  
We can set two values for num1 and num2 to identify the number of input values.
       
      class cfg extends uvm_object;
      `uvm_object_utils(cfg)
       int num1;
       int num2;
       endclass  

Test class will contain a handle for environment and a handle for cfg class  

       class basic_test extends uvm_test;
       env env_h;
       cfg cfg_h;
       endclass

       function void basic_test::build_phase(uvm_phase phase)
       //create object for cfg
       cfg_h = cfg::type_id::create("cfg_h",this);

       //Randomization  
       cgf.randomize();  

       //set database of cfg class type
       uvm_config_db #(cfg)::set (this,"env_h","cfg",cfg_h)
       env_h = env::type_id::create("env_h",this);
       endfunction    

Environment class will contain a handle of cfg class and a dynamic array of handles for num1_agent and num2_agent.  
In the build phase, configuration database is retrieved, and depending on the values of num1 and num2, required number of agents are created.  

       class env extends uvm_env;  
       cfg cfg_h;
       num1_agent  agt_num1[];
       num2_agent agt_num2[];
       endclass  

       function void env:build_phase(uvm_phase phase)
       if (!uvm_config_db #(cfg)::get (this,"","cfg",cfg_h))
       `uvm_fatal(get_type_name(),"Failed to get cfg in env")   
       endfunction  

