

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



   



       



The uvm_pool is a parameterized class that implements a pool data structure same as System Verilog associative array and it can be allocated based on demand. The items in the pool can be shared across different verification components as pass by reference. On copying the uvm_pool object, it copies the class handle instead of copying an entire associative array.

POOL

                             Figure.1.uvm_pool hierarchy
uvm_pool class declaration:

class uvm_pool # (type KEY = int, T = uvm_void) extends uvm_object

uvm_pool methods
Method	Function	Description
new	function new (string name = "")	Creates a new pool with the given name
get_global_pool	static function this_type get_global_pool ()	Returns the singleton global pool for the item type, T
get_global	static function T get_global (KEY key)	Returns the specified item instance from global pool
get	virtual function T get (KEY key)	Returns item with the given key if one exists, else a new item will be created and returned
add	virtual function void add (KEY key, T item)	Adds the given key value pair to the pool if key does not exist, else it will be overwritten
num	virtual function int num()	Returns the number of keys stored in the pool
delete	virtual function void delete (KEY key)	Removes the item with the given key from the pool
exists	virtual function int exists (KEY key)	Returns 1 if an item with the given key already exists in the pool, else returns 0
first	virtual function int first (ref KEY key)	Returns the key of the first item in the pool via ref argument
last	virtual function int last (ref KEY key)	Returns key of the last item in the pool via ref argument
next	virtual function int next (ref KEY key)	Returns key of the next item in the pool via ref argument
prev	virtual function int prev (ref KEY key)	Removes key of the previous item in the pool via ref argument
                           Tabular column.2.uvm_pool methods
Below figure shows the output of uvm_pool methods.

uvm_pool1

                             Figure.2.Output of uvm_pool methods
Items created in pool is BJT:1 , kachori:2 , silicon_crew:3.

uvm_pool name given here is pool_name.

pool_name.exists("kachori"), this will return 1 because kachori is there in pool.

pool_name.exists("five"), this will return 0 because five is not there in pool

pool_name.num(), this gives the number of items in pool, i.e 3.

pool_name.get("silicon_crew"), this gives the id we're giving i.e 3.

pool_name.prev(team), here the output is kachori, because before we've set team to silicon_crew, previous team of silicon_crew is kachori.

pool_name.next(team), here the output is silicon_crew, because before we've set team to kachori , next team of kachori is silicon_crew.

pool_name.first(team), this gives first item in pool, i.e BJT.

pool_name.last(team), this gives last item in pool, i.e silicon_crew.

pool_name.delete("kachori"), this will delete kachori from the pool.

Github lab link: https://github.com/muneeb-mbytes/UVM_Course/blob/b7_team_kachori/uvm_pool/pool_method/pool_method.sv

Github log file link: https://github.com/muneeb-mbytes/UVM_Course/blob/b7_team_kachori/uvm_pool/pool_method/pool_method.log

uvm_event
The uvm_event class is an extension of the uvm_event_base class. The uvm_event_base class is a wrapper class around the SystemVerilog event construct. uvm_event_base class is an abstract class.

Events are static objects useful for synchronization between the process. Event operations are of two staged processes in which one process will trigger the event, and the other processes will wait for an event to be triggered.

event1

                             Figure.3.uvm_event hierarchy
UVM Event Syntax

   uvm_event event_name; // Event declaration

   event_name = new(); // Creating an event

   event_name.trigger();  // Triggering event

   event_name.wait_trigger(); // Waiting for event trigger
Footer
© 2022 GitHub, Inc.
Footer navigation
[Terms](https://docs.github.com/en/github/site-policy/github-terms-of-service)
[Privacy](https://docs.github.com/en/github/site-policy/github-privacy-statement)
[Security](https://github.com/security)
[Status](https://www.githubstatus.com/)