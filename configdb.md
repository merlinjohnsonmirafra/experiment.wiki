# **UVM_CONFIG** 

**1.how can we set 4 values of data using uvm_config_db?**  

We can set 4 values using set and get method in uvm_config_db.   

Example:    
![image](https://user-images.githubusercontent.com/110484152/206482765-d5a5859d-9a84-4f3a-bead-d68a2fe11597.png)


class config;  
int a,b,c,d;  
endclass  

interface value_if;  
set 
 