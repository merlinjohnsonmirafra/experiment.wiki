## I2C  (Inter Integrated Circuit)

I2C is serial communication and synchronous protocol, that allows a master to initiate communication with a slave device.  
I2c connect many peripherals which is work as slow speed, its normally used for short distance communication means communication within same circuit board.


![basic_i2c](https://user-images.githubusercontent.com/110448382/215161279-772dc9cf-ac97-42cf-ac49-fb8c64da4534.png)  

                         Figure 1: Basics of I2C communication protocol


I2C is a Bi-directional bus, meaning the master can both write to the slave and read from the slave.  
it is have two serial bus lines between master and slave, serial clock (SCL) and serial data (SDA). 
I2C is multi-master multi-slave.
it is half duplex (either master or slave can send data at same time through SDA line). either read or write operation possible via bus at a single time. 


Block Diagram: 
![diagram_i2c](https://user-images.githubusercontent.com/110448382/215161366-b939f561-fb2a-4e80-bab1-8fbc83b4268b.png)  

                         Figure 2: Diagram of I2C communication protocol



here in block diagram 5 device connected to the same I2C bus.
R1 and R2 are the pull-up register which required for I2c devices to communicate properly.  
If address width is 7-bit then we can have 128 slave addresses or if 10-bit then we can have 1024 slave addresses.

**SCL :** clock signal line (serial clock used for all data communication)  
**SDA :** data signal line (serial data)


**I2c communication speed :**  

-> Standard Mode : 100 Kbps  
-> Fast Mode : 400 Kbps  
-> Fast Mode Plus : 1 Mbps  
-> High-Speed Mode : 3.4 Mbps  
-> Ultra Fast Mode : 5 Mbps  


---
why I2C protocol required?  

why one might want to communicate over I2C, you must first compare it to the other available options to see how it differs.

What's Wrong with Serial UART Ports?    

![image](https://user-images.githubusercontent.com/110484152/215242971-10b2d431-daa0-4f3c-af21-c99c45a30291.png)  

                                         Block diagram of an asynchronous serial system.  

Because serial ports are asynchronous (no clock data is transmitted), devices using them must agree ahead of time on a data rate. The two devices must also have clocks that are close to the same rate, and will remain so--excessive differences between clock rates on either end will cause garbled data.

Asynchronous serial ports require hardware overhead--the UART at either end is relatively complex and difficult to accurately implement in software if necessary. At least one start and stop bit is a part of each frame of data, meaning that 10 bits of transmission time are required for each 8 bits of data sent, which eats into the data rate.

Another core fault in asynchronous serial ports is that they are inherently suited to communications between two, and only two, devices. While it is possible to connect multiple devices to a single serial port, [bus contention](https://learn.sparkfun.com/tutorials/serial-communication#common-pitfalls) (where two devices attempt to drive the same line at the same time) is always an issue and must be dealt with carefully to prevent damage to the devices in question, usually through external hardware.

Finally, data rate is an issue. While there is no theoretical limit to asynchronous serial communications, most UART devices only support a certain set of fixed baud rates, and the highest of these is usually around 230400 bits per second.

What's Wrong with SPI?  

![image](https://user-images.githubusercontent.com/110484152/215243014-f632cf1d-cc9f-4fe1-8099-2a65ca68169a.png)  

                                                   Block diagram of an SPI system.  

The most obvious drawback of SPI is the number of pins required. Connecting a single controller [[1]](https://learn.sparkfun.com/tutorials/i2c#controller-peripheral) to a single peripheral [[1]](https://learn.sparkfun.com/tutorials/i2c#controller-peripheral) with an SPI bus requires four lines; each additional peripheral device requires one additional chip select I/O pin on the controller. The rapid proliferation of pin connections makes it undesirable in situations where lots of devices must be connected to one controller. Also, the large number of connections for each device can make routing signals more difficult in tight PCB layout situations.

SPI only allows one controller on the bus, but it does support an arbitrary number of peripherals (subject only to the drive capability of the devices connected to the bus and the number of chip select pins available).

SPI is good for high data rate full-duplex (simultaneous sending and receiving of data) connections, supporting clock rates upwards of 10MHz (and thus, 10 million bits per second) for some devices, and the speed scales nicely. The hardware at either end is usually a very simple shift register, allowing easy implementation in software.

Enter I2C - The Best of Both Worlds!  

![image](https://user-images.githubusercontent.com/110484152/215243303-30006d03-5a1f-4d28-8de5-b0123dfe4f7c.png)  
 
                                                  Block diagram of an I2C system  

I2C requires a mere two wires, like asynchronous serial, but those two wires can support up to 1008 peripheral devices. Also, unlike SPI, I2C can support a multi-controller system, allowing more than one controller [[1]](https://learn.sparkfun.com/tutorials/i2c#controller-peripheral) to communicate with all peripheral devices on the bus (although the controller devices can't talk to each other over the bus and must take turns using the bus lines).

Data rates fall between asynchronous serial and SPI; most I2C devices can communicate at 100kHz or 400kHz. There is some overhead with I2C; for every 8 bits of data to be sent, one extra bit of meta data (the "ACK/NACK" bit, which we'll discuss later) must be transmitted.

The hardware required to implement I2C is more complex than SPI, but less than asynchronous serial. It can be fairly trivially implemented in software.