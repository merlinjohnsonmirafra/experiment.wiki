# **UVM_CONFIG** 

**1.how can we set 4 values of data using uvm_config_db?**  

We can set 4 values using set and get method in uvm_config_db.   

Example:  

class config;  
int a,b,c,d;  
endclass  

interface value_if;  
set 
 