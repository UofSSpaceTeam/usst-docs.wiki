The Rover is controlled by a collection of computers running python code and communicating via robocluster. The two raspberry pis in the rover handle supporting wifi connections and supplying internet to the rest of the network. The setup of those Pis is documented [here](https://github.com/UofSSpaceTeam/usst-docs/wiki/Rover-Pi-Setup), and the software is documented [here](https://github.com/UofSSpaceTeam/usst-docs/wiki/Rover-Software)

## Network
The network uses addresses in the range 10.0.0.0/24.
First Raspberry pi - 10.0.0.6  
Second Raspberry pi - 10.0.0.5  
DHCP Range - 10.0.0.100-199  
Default Gateway - First Raspberry pi - 10.0.0.6  

Having predicable static addresses is important for some of the network communication, but most of the communication between processes is capable of dynamically identifying peers, and only needs to know the network (10.0.0.0/24)

