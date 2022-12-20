## Jtag environment yaml  

**UVMF Environment Packages**  

* UVMF uses a separate environment level YAML configuration file to generate the environment level classes.    
* The classes for the environment, its configuration, and sequence are included in the generated environment package.    
* It can optionally include predictor and scoreboard classes.  
* The environment package can be reused when a block level UVMF testbench is being used as part of a subsystem/chip
level testbench.    
* The environment config file (JTAG_environment.yaml) is covered the more details.    

Code Snippet:  







The snippet  shows the  UVMF code generator to create an  environment with name ‘JTAG_env_pkg’  

Tells UVMF code generator to include 1 x Jtag_agent_a and 1 x Jtag_agent_b.  
-name defines the instance name    
-type is the name of the agent given by the user in the interface YAML configuration file  


Analysis_ports:  

* Analysis_ports defines UVMF code generator to include a component of type ALU_predictor with instance name  ALU_pred.  
* This ALU_predictor component has not been defined yet and will be described in a separate YAML configuration file.  
* These allow the user to specify analysis exports & ports to add to the environment class, typically implemented when the block level environment is to be utilized within a larger system level UVM testbench.
* We don’t need to specify anything here for the ALU testbench.  










