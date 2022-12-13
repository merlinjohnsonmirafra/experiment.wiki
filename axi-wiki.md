





















## Advantages  

*  Independently acknowledged address and data channels.
*  Out-of-order completion of bursts.
*  Exclusive access (atomic transaction)
*  System level cache support.
*  Access security support.
*  Unaligned address & byte strobe.
*  Static burst, which allows bursts to FIFO memory.
*  Low power mode.

## Uses
* The AXI4 protocol is used as a standard interface to connect components that wish to exchange data. 
* The interface can be used to connect a single master, that generates data, to a single slave, that receives data. 
* The protocol can also be used when connecting larger numbers of master and slave components. 
* The protocol supports multiple data streams using the same set of shared wires, allowing a generic interconnect to be constructed that can perform  upsizing, downsizing and routing operations.
* The AXI4 interface also supports a wide variety of different stream types. 
* The stream protocol defines the association between Transfers and Packets.  


## Timing Diagram  


## 1.Write Transaction : single data item  
  
In this process of write transaction for a single data,we are using different channels to complete the process.  

Write transaction involves following channels:  
1.Write Address(AW)  
2.Write(W)  
3.Write Response(B)  

Initially, there will be a handshake on the Write Address(AW) channel.  
The handshake is where the master communicates the address of the write to the slave.  
The handshake has the following sequence of events:
* The master puts the address on AWADDR and  asserts AWVALID in clock cycle 2.  
* The slave asserts AWREADY in clock cycle 3 to indicate its ability to receive the address value.  
* The handshake completes on the rising edge of clock cycle 4.   
 
After this first handshake,the master transfers the data to the slave on the Write(W) channel.   
 
The data transfer has the following sequence of events:  
* The slave is waiting for data with WREADY set to high in clock cycle n.    
* The master puts the data on the WDATA bus and asserts WVALID in clock cycle n+2.  
* The handshake completes on the rising edge of clock cycle n+3.  

Finally,the slave uses the Write Response(B) channel,to confirm that the write transaction has completed once all WDATA has been received.  
 
The write response has the following sequence of events:  
* The master asserts BREADY.      
* The slave drives BRESP to indicate success or failure of the write transaction, and asserts BVALID.  
The handshake completes on the rising edge of clock cycle n+4. 
 

## 2.Write transaction : multiple data items   
 
AXI is a burst-based protocol, which means that it is possible to transfer multiple data in a singletransaction. We can transfer a single address on the AW channel to transfer multiple data, with associated burst width and length information.   
 
In this case, the AW channel indicates a sequence of three transfers, and on the W channel, we see three data transfers.
The master drives the WLAST high to indicate the final WDATA. This means that the slave can either count the data transfers or just monitor WLAST.  
Once all WDATA transfers are received, the slave gives a single BRESP value on the B channel. One single BRESP covers the entire burst. If the slave decides that any of the transfers contain an error, it must wait until the entire burst has completed before it informs the
master that an error occurred.  

## 3.Read transaction: single data item  
It describes the  process of a read transaction for a single data item, and the different channels used to complete the transaction.  

This write transaction involves the following channels:
1. Read Address (AR)
2. Read (R)
First, there is a handshake on the Read Address (AR) channel.  

The handshake has the following sequence of events:
* In clock cycle 2, the master communicates the address of the read to the slave on ARADDR and asserts ARVALID.
* In clock cycle 3, the slave asserts ARREADY to indicate that it is ready to receive the address value.
The handshake completes on the rising edge of clock cycle 4.
Next, on the Read (R) channel, the slave transfers the data to the master.   

The data transfer handshake has the following sequence of events:
* In clock cycle n, the master indicates that it is waiting to receive the data by asserting RREADY.
* The slave retrieves the data and places it on RDATA in clock cycle n+2. In this case,because this is a single data transaction, the slave also sets the RLAST signal to high.
At the same time, the slave uses RRESP to indicate the success or failure of the read transaction to the master, and asserts RVALID.
* Because RREADY is already asserted by the master, the handshake completes on the rising edge of clock cycle n+3.  


## 4.Read transaction: multiple data items  

The AXI protocol also allows a read burst of multiple data transfer in the same transaction. This is similar to the write burst that is described in Write transaction: multiple data items.  

In this example, we transfer a single address on the AR channel to transfer multiple data items, with associated burst width and length information.
Here, the AR channel indicates a sequence of three transfers, therefore on the R channel, we see three data transfers from the slave to the master.
On the R channel, the slave transfers the data to the master. In this example, the master is waiting for data as shown by RREADY set to high. The slave drives valid RDATA and asserts RVALID for each transfer.
One difference between a read transaction and a write transaction is that for a read transaction there is an RRESP response for every transfer in the transaction. This is because, in the write transaction, the slave has to send the response as a separate transfer on the B channel.   
  
In the read transaction, the slave uses the same channel to send the data back to the master and to indicate the status of the read operation.  

If an error is indicated for any of the transfers in the transaction, the full indicated length of the transaction must still be completed. There is no such thing as early burst termination. 
