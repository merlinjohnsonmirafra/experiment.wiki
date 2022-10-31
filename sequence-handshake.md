**code snippet**   

transaction class:  

    class my_transaction extends uvm_sequence_item;
  
    `uvm_object_utils(my_transaction)
  
    rand bit cmd;
    rand int addr;
    rand int data;
    
    constraint c_addr { addr >= 0; addr < 256; }
    constraint c_data { data >= 0; data < 256; }
    
    function new (string name = "");
      super.new(name);
    endfunction
    
    function string convert2string;
    return $sformatf("cmd=%b, addr=%0d, data=%0d", cmd, addr, data);
    endfunction

    function void do_copy(uvm_object rhs);
      my_transaction tx;
      $cast(tx, rhs);
      cmd  = tx.cmd;
      addr = tx.addr;
      data = tx.data;
    endfunction
    
    function bit do_compare(uvm_object rhs, uvm_comparer comparer);
      my_transaction tx;
      bit status = 1;
      $cast(tx, rhs);
      status &= (cmd  == tx.cmd);
      status &= (addr == tx.addr);
      status &= (data == tx.data);
      return status;
    endfunction

    endclass: my_transaction   


sequence class:  

     class sequence1 extends uvm_sequence#(transaction);
     `uvm_object_utils(sequence1)
      transaction trans;

     function new(string path = "sequence1");
     super.new(path);
     endfunction

     virtual task body();
     repeat(3) begin

     //creating an item
     trans = transaction::type_id::create("trans");
 
     //call the start_item task which will send the object to driver
     start_item(trans);
    `uvm_info("Sequence","\nstart_item() function call done",UVM_NONE);

    //randomizing
     assert(trans.randomize);
    `uvm_info("Sequence",$sformatf("random value, a:%0d , b:%0d" ,trans.a,trans.b), UVM_NONE);

    //call finish_item method so that sequence waits untill the driver
    //lets the sequencer know that this item has finished
     finish_item(trans);
    `uvm_info("Sequence","finish_item() function call done",UVM_NONE);

    end
    endtask

    endclass   


Driver class:  

     class driver extends uvm_driver#(transaction);
    `uvm_component_utils(driver)
     transaction trans;

     function new(input string inst = "DRV", uvm_component c);
     super.new(inst,c);
     endfunction

     virtual task run_phase(uvm_phase phase);
     trans = transaction::type_id::create("trans");
     forever begin

     //get an item from sequencer using get method
     seq_item_port.get_next_item(req);
     `uvm_info("Driver", $sformatf("Item from sequencer, a : %0d b:%0d", req.a, req.b), UVM_NONE);

     //call the put method to send the request item back to sequencer
     seq_item_port.item_done();
     end
     endtask

     endclass   



As we know the uvm_sequence class is a parameterised class. Here, we are creating a class "sequence1" by extending the uvm_sequence class and passing a parameter "transaction" which is our extended class of uvm_sequence_item where we ate creating data transactions. As these are object classes, we need to register it using `uvm_object_utils(). Function new for creating a memory block for the class (same as system Verilog). We can define the predefined methods inside the body() method which is already present in the uvm_sequence class. Here, we are using the object "trans" to the transaction class and creating it using the create() method. Firstly the sequence is waiting for the driver's response using the wait_for_grant() method. Once the grant is received it will randomize the transactions using randomize() function. Then it will create a send request to the driver using the send_request() method. Once the request is received wait_for_item() method will be executed.  

As we know same as uvm_sequence class, the uvm_sequence driver is also a parameterised class. Here, we are creating the driver class by extending the uvm_driver class. Here, we are using the build phase for building the transaction in this class. Then run phase is using the predefined methods because the run phase is used for time-consuming operations. seq_item_port.get_next_item(t) is used to send a request to the sequence for getting the transaction. Once the item is sent and the operation is done seq_item_port.item_done() will executed.

Now, after sequence item , we need to create agent class.  

Here, we are creating an agent class "agent" by extending the uvm_agent class which is already present in the object class. Using `uvm_component_util , we are registering our "agent" class. After that declare the object for the driver and sequencer class. Then, create the constructor [function new()] for the class "agent". Inside the build phase create the driver and sequencer using the "factory create method". Inside the connect phase, connecting the driver and sequencer.

Now, after this, we need to create an environment class.  

Here, we are creating the "environment" class by extending the uvm_env class which is already predefined in the uvm_object class. Using `uvm_component_utils() for registering the class. Then, in the next line create an object to the "agent" class. After that declare a constructor function new for the environment class. Inside the bulid_phase, build the "agent" class.

Now, after creating an environment class we need to create test class. Below code is showing the creation of the test class.  
Here, we are declaring the class "test" by extending the uvm_test. Declaring the object for sequence and environment. After that, use the function new constructor for the "test" class. Inside the build_phase, build the "environment" and the "sequence1" class using the factory create method. Inside the run_phase, we raise the objection and then use the start method, where the source is a sequence and the destination is a sequencer. After completion of the task drop the objection.
  


