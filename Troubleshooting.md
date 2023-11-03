Welcome to the Troubleshooting and FAQs page for our Lego Assembly/Disassembly Assistant project. We understand that you may encounter some issues or have questions while using our system. This page provides solutions to common problems and answers to frequently asked questions to assist you in resolving issues and understanding the system better.
Below are some common problems you may encounter while setting up or using our assistant, along with their possible solutions.

### Problem 1: The jetson nano doesn't boot / gets stuck during boot / boots into a black screen
This occurred three times during our development. 
Try connecting the jetson to different monitors with different hdmi cables to make sure it's not a connection problem.
Sometimes an recently installed package, which influenced the graphic settings can cause that problem. An example would be the installation of any Remote-Desktop or Monitor-Size adjusting packages. If you can still connect to your jetson via SSH or VNC you can try to uninstall that package, but the settings might not be reversed by that.


If the problem still occurs unfortunately the easiest and fastes method is to reflash your jetson nano.

### Problem 2: Browser doesn't connect via HTTPS
This is a know issue with Google Chrome. 
Solution:
- Make sure the connection works via HTTP. 
- Make sure there are no error messages while generating the HTTPS-Keys
- Try deleting your Browser history, whithout closing the docker container. After that try reconnecting again via HTTPS
- According to other sources switching fort and back to Inkognito-Mode might help (not confirmed by us).

### Problem 3: Jetson running slow / not loading / crashing
Make sure you have enough swap-space. We testet with a swap-file of 8 GB


### Problem 4: The Jetson Nano has no internet or the host connection is not working
In our testing we encountered this issue multiple times. One day the connection would work fine, the next day it stopped working without changing any configuration. To fix this issue make sure to redo the steps provided in the host connection part of the [Installation](installation) page.


### Problem 5: The client computer and the Jetson nano are not connecting
This would happen regularly for us. To fix this issue uncheck the internet "sharing" in the network settings of your client computer and then check it again. In our case after doing this the network on the client computer that is connected to the jetson would change its IP settings. Make sure to re-apply these settings according to the [Installation](installation) page.