Here are the steps to get the video-sphere working:

Installing gstreamer:
`sudo apt install gstreamer1.0-tools gstreamer1.0-plugins-bad gstreamer1.0-plugins-base gstreamer1.0-plugins-good`

Assumptions:
- Camera streaming script on the Pi auto starts and sends video over udp to 3.3.3.33

1. Make sure the host machine has the ip `3.3.3.33`
1. Plug in the Oculus DK2.
1. Open the "Voysys VR player"
1. Click the "Open Scene" button
1. Find the `.pv` file for the camera setup (solo.pv for single camera, backpack.pv for two cameras)
1. Connect Raspberry pi(s) to the host machine network.
1. Turn on the Raspberry pi(s) with the Pi camera plugged in.
1. A few seconds later the stream should show up on the Voysys player.
1. Put on Oculus and hover over the health warning confirmation to dismiss it.
1. ???
1. Profit

The Oculus may display a message that the app is unsupported, and to go into the general settings to allow it. Open the Oculus store software, click on the gear icon and select Settings. Go to General, and flip the slider to allow unsupported apps.