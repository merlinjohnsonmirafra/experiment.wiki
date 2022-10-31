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
  


