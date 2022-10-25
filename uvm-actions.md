UVM_action:    

uvm_action is the behavior of the simulator during each uvm_severity defined.  

There are in total six Simulator behaviours which can be associated with a particular UVM Reporting Severity depending upon the users choice.   

1.UVM_EXIT  
2.UVM_COUNT  
3.UVM_DISPLAY  
4.UVM_LOG  
5.UVM_CALL_BACK  
6.UVM_NO_ACTION  

Modify Simulator Default Action:  

UVM allows to bind a Reporting Severity with a particular valid Simulator Action. Usually its done inside the start_of_simulation() phase.  

Actions can be assigned using set_report_*_action() functions. These can be done for one or all in the priority order from lowest to highest. 
 
set_report_severity_action(Severity, Action);[Lowest Priority]  
set_report_id_action(ID, Action);  
set_report_severity_id_action(Severity, ID, Action);[Highest Priority]   

 
