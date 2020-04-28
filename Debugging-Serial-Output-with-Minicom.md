This document explains how to debug a small embedded device with no interface via its serial terminal using Minicom. This allows one to insert print statements and view the output.

First install minicom if its not already in your system with:

```sudo apt install minicom```

Then confirm which ports you are going to use. For the Kendryte board since all its inputs/outputs are through the USB-C port it will be the same port used to flash the board. So type the following to find that port.

```tree /dev/serial```

You should see output like this