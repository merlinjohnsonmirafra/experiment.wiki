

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

      class compA extends uvm_component;
      `uvm_component_utils(compA)
       uvm_event e1;

       function new(string name = "compA", uvm_component parent = null);
       super.new(name, parent);
       endfunction

       task run_phase(uvm_phase phase);
       super.run_phase(phase);
       e1 = uvm_event_pool::get_global("myevent");

      `uvm_info(get_type_name(),$sformatf("%0t: Before triggering the event", $time),UVM_LOW)
       #5;
       e1.trigger();
       `uvm_info(get_type_name(),$sformatf("%0t: After triggering the event", $time),UVM_LOW)
       endtask
       endclass

       class compB extends uvm_component;
       `uvm_component_utils(compB)
        uvm_event e1;

        function new(string name = "compB", uvm_component parent = null);
        super.new(name, parent);
        endfunction
 
        task run_phase(uvm_phase phase);
        super.run_phase(phase);
        e1 = uvm_event_pool::get_global("myevent");

       `uvm_info(get_type_name(),$sformatf("%0t: waiting for the event", $time),UVM_LOW)
        e1.wait_trigger();
       `uvm_info(get_type_name(),$sformatf("%0t: event is triggered", $time),UVM_LOW)
        endtask
        endclass

        class compC extends uvm_component;
        `uvm_component_utils(compC)
         uvm_event e2;

         function new(string name = "compC", uvm_component parent = null);
         super.new(name, parent);
         endfunction

   Output:  

  ![pool ss](https://user-images.githubusercontent.com/110484152/200222577-722e7780-b246-45cd-8a18-dce87f7103cf.png)  

                                        Fig 3: Output of uvm_event_pool  

Explanation    

CompA triggers the event after 5 time-units and compB and compC waits for the event to be triggered. After 5 units  compA will be after trigger the event and compB and compC will get trigger the event   

`uvm_event_pool::get_global(“myevent”)` returns an event handle with the event name as “myevent”.    
The compB has uvm_event instance name as e1 and componentC has uvm_event instance name as e2. But both event instances refer to the same event.



sr. no. |**Methods**         |**Description**|  
|:--|:----------------------------------- | :-------------| 
|1.| function new ( string name = “” )    | Creates pool for the given name |      
|2.| static function T get_global ( KEY key )     |Returns the specified item instance from the global item pool|   
|3.| static function this_type get_global_pool () | Returns the singleton global pool for the item of type T.y|  
|4.| virtual function string get_type_name()   | Returns type name of this object|  
|5.| virtual function T get ( KEY key )  |Returns the object item for the given string key. If no item exists by that key, it creates a new item and returns the same for that key.|    
|6.| virtual function void delete ( KEY key )   | Removes the item from the pool for the given key.|   

   



       



