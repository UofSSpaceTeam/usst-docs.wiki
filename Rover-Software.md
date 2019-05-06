# How to Use it
All the rover software is contained in the rover-software repository. It uses a communication system that is inspired by, but seperate from, robocluster. Most of the important code goes in the `processes` folder. To create a new process, start with this template.
```
import sys
import os

root_path = os.path.abspath(os.path.join(os.path.dirname(__file__), "../"))
if root_path not in sys.path: sys.path.append(root_path)

from communication_core.device import Device


class Thing(Device):
    def __init__(self):
        super().__init__()
        self.x = 0

    @Device.on_request("example_endpoint")
    def add_one(self, data):
        print("Received endpoint request")
        return data + 1

    def main(self):
        print("Launching")
        print(self.request("example_endpoint", 5))
        while True:
            pass


if __name__ == "__main__":
    Thing().run()
```



# How it works




Discovery happens on port 503 via UDP, and Data uses ZMQ REQ/ROUTER socket via TCP

Discovery protocol
Device keeps database of all available endpoints, with their source IP addresses
If an endpoint shows up at a new address, replace existing entry in database
All active endpoints broadcast presence every 0.1s
No data connections should be attempted until slightly after startup, to allow these messages to be received

Message is list of endpoints hosted. IP sending it is noted by receiver



Data Protocol
Devices expose services under an endpoint
Only one device should ever host a specific endpoint
When something wants to communicate with a topic, it sends a request and gets a reply
IP to send request to is identified by discovery system based on the endpoint you want to connect to
Endpoint is included in request, as single IP might serve multiple endpoints.
A ZMQ socket is opened when the first request is attempted to an IP, and kept open until a message fails to get reply
Devices must be designed to allow for delay or failure in sending or receiving messages

Message format - Requests and responses are distinguished by ZMQ
(endpoint, message) for request
(True, message) for response
(False, None) as response for when connection fails