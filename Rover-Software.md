TODO - If connection was prevously established, and fails, make single attempt to re-establish, Rename communication_core to core, misc to common. Make request decorator use function name as endpoint, make request arg default to None

All the rover software is contained in the rover-software repository. It uses a communication system that is inspired by, but seperate from, robocluster. 
## Layout
The `processes` folder contains top-level scripts that handle various functionality. If there's multiple scripts related to a single process, make a subfolder here. The `core` folder holds the code for handling commmunication between processes, as well as scripts for launching and managing processes. The 'common' folder contains general code that may be used by multiple processes. Things in here should not be specific to any one process.
### Imports
All imports from other files in the project should be done from the root folder in the repository. To make it possible to import from this folder, we add these two lines
```
root_path = os.path.abspath(os.path.join(os.path.dirname(__file__), "../"))
if root_path not in sys.path: sys.path.append(root_path)
```
This example goes one directory up, and adds that one to the root path. If your script is more then one folder down from the root, replace `../` with `../../` as nessisary. If your script is already in the root folder, this isn't necessary.

## Processes
Most of the important code goes in the `processes` folder. To create a new process, start with this template.
```
import sys
import os

root_path = os.path.abspath(os.path.join(os.path.dirname(__file__), "../"))
if root_path not in sys.path: sys.path.append(root_path)

from communication_core.device import Device


class Example(Device):
    def __init__(self):
        super().__init__()
        self.data

    @Device.on_request
    def example_endpoint(self, data):
        if data is not None:
            self.data = data
        return self.data

    def main(self):
        print("Launching")
        print(self.request("example_endpoint", 5))
        while True:
            pass


if __name__ == "__main__":
    Example().run()
```

### Communication
The processes make TCP connections to each other. Devices provide 'endpoints' identified by a string, and other devices can send requests to them, and receive replys. All messages passed to or replied from a request must be parseable in json. 
### Structure
Your class should inherit from Device. Make sure to call the base class constructor. Override the main() method, and put your code there. Run the code by instantiating the class and calling the run() method from the base class.

To handle incoming messages, add a function with the decorator `@Device.on_request` This function will run on a seperate thread whenever another process requests that endpoint, where the endpoint name is the function name. It should return quickly, as a long delay here will cause the process making the request to time out. This function will be called on a seperate thread then the main loop

To make a request to an endpoint, use `success, reply_data = self.request(request_data)` Success will be false if the connection failed. If this happens, it's likely that the request fails, but also possible that the reply fails to send. This can also happen when python encounters an error processing the reply. Processes should be capable of handling intermittent conection dropouts.

For consistancy, we should treat endpoints like parameters. Sending a value will set them, and it will return the value it's set to. Sending None should read the value without setting it. This is up to the processes themselves to implement, and is optional, not all endpoints will fit this pattern.

## How it works
Each process listens on a TCP port for requests to it's endpoints. The TCP sockets use ZMQ, with a REQ/REP pattern. ZMQ sockets give us defined message boundries, and allow the server to handle sending responses to multiple clients at a time. Because multiple processes can't listen on the same TCP port, the first one to start uses 1428, and additional processes on the same machine increment that value by one each time until they get a free one. A connection is established when the first request is made, and kept open either until the program closes, or a message fails to send. A new connection is attempted if another request is made.

The way each process learns about the endpoints provided by other processes is via UDP port 1428. Each process sends multicast packets on this port several times a second, with a list of endpoints, and the ports they are accessable at. The address to reach the endpoints at is taken from the source address on the UDP packet.


