# **UVM_action**   

UVM_action is the behaviour of the simulator during each uvm_severity defined.     

  
![image](https://user-images.githubusercontent.com/110484152/198092247-96952116-1b70-4c9a-a832-4b3eca72cc61.png)

                          
                                                 Fig 1 : UVM_action 
 

There are in total six Simulator behaviours which can be associated with a particular UVM Reporting Severity depending upon the users choice.   

1. **UVM_EXIT**    
   Exit from simulation immediately.  

2. **UVM_COUNT**    
   Increment global error count  

3. **UVM_DISPLAY**    
   Display message on console  

4. **UVM_LOG**  
   Captures message in a named file    

5. **UVM_CALL_BACK**    
   Calls callback method  

6. **UVM_NO_ACTION**   
   Do nothing       

7. **UVM_CALL_HOOK**  
    Callback hook method  


The default simulator action  associated with each of these Severity.  

1. UVM_FATAL  - UVM_DISPLAY | UVM_EXIT  
2. UVM_ERROR  - UVM_DISPLAY | UVM_COUNT  
3. UVM_WARNING - UVM_DISPLAY  
4. UVM_INFO  -  UVM_DISPLAY  


**code snippet**

    task run_phase(uvm_phase phase);
    super.run_phase(phase);
    `uvm_info("AGT","This is id1 (info_none)", UVM_NONE);
    `uvm_info("AGT","This is id2 (info_low)", UVM_LOW);
    `uvm_info("AGT","This is id3 (info_medium)", UVM_MEDIUM);
    `uvm_info("AGT","This is id4 (info_high)", UVM_HIGH);
    `uvm_info("AGT","This is id5 (info_full)", UVM_FULL);
    `uvm_info("AGT","This is id6 (info_low)", UVM_LOW);
    `uvm_info("AGT","This is id7 (info-UVM_DEBUG)",UVM_DEBUG);
     endtask


**Modify Simulator Default Action** 

UVM allows to bind a Reporting Severity with a particular valid Simulator Action. Usually its done inside the start_of_simulation() phase.  

Actions can be assigned using set_report_*_action() functions. These can be done for one or all in the priority order from lowest to highest. 
 
* set_report_severity_action(Severity, Action);
* set_report_id_action(ID, Action);  
* set_report_severity_id_action(Severity, ID, Action);     


Using these methods, user can set the verbosity levels and set actions.    

function void set_report_severity_action
(uvm_severity severity,uvm_action action)  

function void set_report_id_action
(string id,uvm_action action)  

function void set_report_severity_id_action
(uvm_severity severity,string id,uvm_action action)


**Code Snippet**



 


**Output**





