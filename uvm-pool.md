# UVM_OBJECT_STRING_POOL #(T)  

This provides a specialization of generic uvm_pool #(KEY,T) class for an associative array of uvm_object based objects indexed by string. Specialization of uvm_object_string_pool class includes  uvm_event_pool. The uvm_event_pool means that uvm_object_string_pool storing uvm_event.   

![image](https://user-images.githubusercontent.com/110484152/200477430-597cbac0-9f0f-4739-a36a-5b8614294baf.png)  

                                             Fig 1: UVM_object_string_pool  

 
**UVM_OBJECT_STRING_POOL #(T)  Methods**

![string pool ss](https://user-images.githubusercontent.com/110484152/200131836-760ce51a-47a6-4b0e-b464-3aa1a4c4b9c2.png)    

                                           Fig 1: uvm_object_string_pool methods    

The uvm_event_pool is the specialization example of the uvm_object_string_pool. The uvm_event_pool maintains a pool of uvm_events that helps to share the uvm_event handle across various testbench components.  uvm_event_pool is a pool that stores the uvm_events. uvm_event is used to synchronize the two processes. If the processes to trigger and wait for a trigger of an event are running in different components then it is required to share the event handle across the components. The uvm_event class makes it easy by providing uvm_event_pool.     

Get the event handle from event pool  

`uvm_event instancename =  uvm_event_pool::get_global(“event_name”)`   

`get_global` : returns the specified item instance from the global item pool.    

code snippet:      






Output:  

  ![pool ss](https://user-images.githubusercontent.com/110484152/200222577-722e7780-b246-45cd-8a18-dce87f7103cf.png)  

                                        Fig 3: Output of uvm_event_pool  

Explanation  


   



       



