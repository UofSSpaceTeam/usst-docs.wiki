---
title: VESC communication
layout: page
---


We are using Benjamin Vedder's brushless DC motor controller to control
all our motors. The VESCs use a custom communication protocol which we
have adopted to use in all our devices. [Here](http://vedder.se/2015/10/communicating-with-the-vesc-using-uart/)
is a page that explains how the procol works. Basically a packet
looks like this:
- 0x2 or 0x3: The packet header.
- Length of data: one byte if the header was 0x2, two bytes if header was 0x3.
- Bytes representing the data.
- Two bytes of checksum.
- 0x3: Stop byte.

The commands available are in commands.c in the [firmware](https://github.com/vedderb/bldc).
Liam Bindle wrote [PyVESC](https://github.com/LiamBindle/PyVESC) to handle communication with
the VESCs and our fork can be found [here](https://github.com/UofSSpaceDesignTeam/PyVESC).
If you implement commands that are in the official VESC command set (in commands.c in the firmware),
fork Liam's project your self, add your changes and submit a pull request. If you implement non-standard commmands
(for the subscription model for example), commit to the USST's fork.
Documentation on how PyVESC works can be found [here](http://pyvesc.readthedocs.io/en/latest/),
which should make it clear how to add new messages to PyVESC.

For Arduinos, we have a library for easy communication with the VESC protocol found
[here](https://github.com/UofSSpaceDesignTeam/rover-embedded/tree/dev/libraries/VESCPacket).
In the rover-embedded repo, the VESCArduinoExample has a sample sketch of how to use the library.
Basically you define a function you want to have called whenever a certain message comes over serial.
The `subscribe` function does the act of pairing your callback function to the desired message.
Note that you must call `init_msg_callbacks` at the beginning of your `setup()` function.
Now you can do whatever you want in the main loop, and your callback will handle the vesc packet
asyncronously.

Valid messages are listed in `VESCPacket.h` in this enum:

```
/*
 * Message types.
 */
typedef enum {
  REQ_SUBSCRIPTION = 36,
  BLINK_LED = 40
} message_t;

```

As you can see, hardly any messages have been implemented. Official VESC firmware uses
messages 0-35, our custum ones start at 36. To add a new message, first give it a name
and value and add it to the `message_t` enum. Follow the struture of the BlinkMessage
class, and define a new class for your message.

```
/*
 * You can define a class to contain and parse the values
 * of the VESC Message you are using.
 * These classes should only be used for packing and unpacking
 * bytes, everything else should be done in another function or class.
 */
class BlinkMessage : public VESCMessage{
public:
    int id = 40;
    int value; // should just be 0 or 1
    BlinkMessage(byte *payload);
    byte *encode() {return NULL;}
};
```

In the source code, try to insert new
messages in an order that matches their numerical id so they are easy to find.
You must define a constructor that parses a series of bytes into the message fields you defined.
Constructor and method implementations should be put in VESCPacet.cpp.
You can use the buffer functions at the top of VESCPacket.h to grab integers and floats from
the byte array. If you want to send a message, you must define the constructor to build
a message based on the information you want to store in it, and an encode method
that takes the message data and turns it into a byte array.
Then just call the `SendVESCPacket` with a message instance to send your message.
The SubscribeMessage is an example of a message that gets sent.

On the Roveberrypy side of the communication, the USBServer publishes incomming messages
using the name of the message class in PyVESC as a key.
