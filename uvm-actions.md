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


The default simulator action  associated with each of these Severity.  

1. UVM_FATAL  - UVM_DISPLAY | UVM_EXIT  
2. UVM_ERROR  - UVM_DISPLAY | UVM_COUNT  
3. UVM_WARNING - UVM_DISPLAY  
4. UVM_INFO  -  UVM_DISPLAY  


**code snippet**

    task run();

     uvm_report_info(get_full_name(),
     "This is information 1",UVM_NONE,`__FILE__,`__LINE__);

     uvm_report_info(get_full_name(),
     "This is information 2",UVM_LOW);

     uvm_report_info(get_full_name(),
     "This is information 3",150);

     uvm_report_info(get_full_name(),
     "This is information 4",UVM_MEDIUM);

     uvm_report_warning(get_full_name(),
     "Warning Messgae from rpting",UVM_LOW);

     uvm_report_error(get_full_name(),
     "Error Message from rpting \n\n",UVM_LOW);
    endtask


**Simulator Action Methods** 

UVM allows to bind a Reporting Severity with a particular valid Simulator Action. Usually its done inside the start_of_simulation() phase.  

Actions can be assigned using set_report_*_action() functions. These can be done for one or all in the priority order from lowest to highest. 
 
* set_report_severity_action(Severity, Action);
* set_report_id_action(ID, Action);  
* set_report_severity_id_action(Severity, ID, Action);     


![image](https://user-images.githubusercontent.com/110484152/198121552-8214fe5b-d143-4377-b4f0-7c3f314b01f7.png)  

                                         Fig 2: Action Methods in UVM Reporting  

**Code Snippet 1**   

      rpt1.set_report_severity_action(UVM_ERROR,UVM_NO_ACTION);
      rpt2.set_report_id_action("rpt2",UVM_LOG);
      rpt3.set_report_severity_id_action(UVM_ERROR,"rpt3",UVM_DISPLAY);
      //rpt4.set_report_severity_action(UVM_WARNING,UVM_EXIT);

**Output**      

![code1 output](https://user-images.githubusercontent.com/110484152/198207635-4f1e79ce-6fee-4a30-a823-000601d82eb0.png)  

                                                 Fig 3:  Action Output 


**Explanation**     


**Code Snippet 2**

      rpt1.set_report_severity_action(UVM_ERROR,UVM_NO_ACTION);
      rpt2.set_report_id_action("rpt2",UVM_LOG);
      rpt3.set_report_severity_id_action(UVM_ERROR,"rpt3",UVM_DISPLAY);
      rpt4.set_report_severity_action(UVM_WARNING,UVM_EXIT);
  


**Output**    


**Explanation** 


**Code Snippet 3**    

       rpt1.set_report_severity_action(UVM_ERROR,UVM_NO_ACTION);
       rpt2.set_report_id_action("rpt2",UVM_LOG);
       rpt3.set_report_severity_id_action(UVM_ERROR,"rpt3",UVM_DISPLAY);
       rpt4.set_report_severity_action(UVM_ERROR,UVM_COUNT);
      

**Output**      


![code1 output](https://user-images.githubusercontent.com/110484152/198207635-4f1e79ce-6fee-4a30-a823-000601d82eb0.png)


**Explanation**



Github code link:  

Github output link:





