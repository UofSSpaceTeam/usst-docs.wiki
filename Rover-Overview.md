The Rover is controlled by a collection of computers running python code and communicating via robocluster. The two raspberry pis in the rover handle supporting wifi connections and supplying internet to the rest of the network.

## Network
The network uses addresses in the range 10.0.0.0/24.
First Raspberry pi - 10.0.0.6  
Second Raspberry pi - 10.0.0.5  
DHCP Range - 10.0.0.100-199  
Default Gateway - First Raspberry pi - 10.0.0.6  

Having predicable static addresses is important for some of the network communication, but most of the communication between processes is capable of dynamically identifying peers, and only needs to know the network (10.0.0.0/24)

TODO:

If connection was prevously established, and fails, make single attempt to re-establish

Rename communication_core to core, misc to common. 

Make request decorator use function name as endpoint, make request arg default to None
