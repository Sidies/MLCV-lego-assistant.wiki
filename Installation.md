In this page, we guide you through the steps to get the project up and running on your own.

> **INFO** The Jetson Nano device comes pre configured from us. If you are using this device you may skip [step 1](#step-1-preparing-the-jetson-nano) and go straight to [step 2](#step-2-preparing-the-client-computer). Username is aiss and the password is 123456

# Step 1 - Preparing the Jetson Nano

## Preparing the Nvidia Jetson Nano device

1. **Flashing the Jetson Nano** First you'll have to flash a microSD card according to the official [Nvidia tutorial](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#prepare) We recommend to use a monitor, mouse, LAN cable and keyboard for the installation and further steps. Continue after you completed the installation setup up.
2. **Install JetPack** We recommend to reflash the jetson using the [SDK-Manager](https://docs.nvidia.com/sdk-manager/install-with-sdkm-jetson/index.html) to make sure every package is installed and up to date.  Using SDK-Manager can be difficult, because it requires a host computer to connect to the jetson via a USB-to-Micro-USB cable. For latest JetPack the host computer must be Ubuntu 18.04. We made bad experiences using a virtual machine, so we recommend installing Ubuntu 18.04 on a hard drive. Make sure you provide enough space, because it downloads and extracts a lot of big files (starting Ubuntu from a USB-Drive would probably not work). \
   We do not recommend installing NVIDIA packages manually on the jetson. In our case this always resulted in the break of multiple dependencies, ultimately forcing you to reflash the jetson and start from scratch.\
   You can find more information about installing JetPack [here](https://docs.nvidia.com/jetson/jetpack/install-jetpack/index.html).
3. (Recommended) **Increase size of SWAP-Partition** We recommend to increase the size of the SWAP-Partition to ensure, that the BackEnd at the nano is not running out of memory, freezing or crashing. Follow instructions [here](https://ploi.io/documentation/server/change-swap-size-in-ubuntu) to change the size. We recommend a SWAP-Partition of double the size of the jetson memory. In our case the RAM was 4 GB so we set the SWAP size to 8GB.
4. (Optional) If you do not have a monitor and want to connect via VNC (only possible after completing the setup through monitor or USB-to-Micro-USB cable) we recommend to not install third-party packages and follow the instructions [here](https://developer.nvidia.com/embedded/learn/tutorials/vnc-setup). After that you can connect from a client computer using a VNC-Software like [VNC Viewer](https://www.realvnc.com/de/connect/download/viewer/).

## Setting up the network on the jetson nano

> **WARNING** Getting the client computer and the Jetson Nano to communicate can be tricky. Make sure to follow the next steps closely. If it doesn't work in the end, double check everything!

> **INFO** It is also possible to connect to the Jetson Nano, if it is in the same network as the client computer. In the following we will guide you through the process of connecting the Jetson Nano directly with a client computer.

To later connect the client pc with the Jetson Nano we will be using a LAN cable that is directly connected from the client computer to the Jetson Nano. For this to work it is required that the wired connection is setup correctly on the Jetson Nano device.

1. **Setup the IP address** Set up the same IP adress, subnet mask and default route on Jetson nano and client-pc. For this open the ubuntu network settings on the Jetson and select the last wired connection. On the opened window go to the _IPv4-Settings_. In this tab select the method _shared to other computers_. Next press the Add button to configurate the network address. The address should be _192\.168.0.10_ the netmask _16_ and the gateway _192\.168.1.21_.

![](uploads/cf929c9232647c4f716eb2f86e87f132/Setup_connection_nano.png){width="850"}

2. **Allow http and https connection ports on the Jetson Nanos firewall** \
   On the nano first install ufw with \
   `sudo apt-get update` \
   `sudo apt-get install ufw` \
   Next enable http and https with

   `sudo ufw allow 80 && sudo ufw allow 443` \
   Keep in mind that you might have to reboot the Jetson for the firewall to work. \
   You may find further information here: [_ufw_](https://wiki.ubuntuusers.de/ufw/) and the [_rules_](https://linuxconfig.org/ubuntu-20-04-open-http-port-80-and-https-port-443-with-ufw) \
   Now you are able to connect to your Nano through LAN via putty\_

# Step 2 - Preparing the client computer

> **INFO** This guide is aimed at using a client computer running Windows 11.

## Setting up the network on the client computer

For connecting the client computer with the Jetson Nano device make sure to follow these steps:

1. Find a LAN cable and connect the Jetson Nano and the client computer directly with the LAN cable to each other. Make sure that the client computer detects the network. For this you should be able to see the network in your network settings. As you can see in the image below, for us its the _Ethernet 5_ network. If you can see the network in the _Advanced network settings_ of your windows client computer (as the image shows) you can proceed. If not there may be issues with your LAN cable.

![](uploads/ec634ee00707347876200e6813135cf4/image.png){width="450"}

2. In the _Advanced network settings_ scroll down until you find the **More network adapter options** button. Press it and a new window should open. Find the Jetson Nano network (for us its Ethernet 5) and double press it. In the opened window select **properties** and then select _Internet protocol Version 4 (TCP/IPv4)_. In these settings add the following IP-Adress _192\.168.1.21_ and the subnet mask _255\.255.0.0_. Then save these settings.

![](uploads/a7122578f0ef28e71b50b08efc4836e4/image.png){width="850"}

3. If would want to share our internet connection with the jetson nano. Under Windows select the network adapter the client computer is currently using for internet connection (in the image its Wi-Fi) and select **properties** in the opened window. Now go to the _Sharing_ tab, allow other networks to use the shared internet and select the Jetson Nano network for sharing (Network 5 in our case).

> **INFO** This step is know to sometimes cause the previously established connection to fail. Check if this step changed the configuration you have done in Step 2. Try rebooting both your nano and the client. Try unplugging and replugging the LAN-cable. Try opening the chrome browser on your nano, sometimes it then establishes the internet connection. Try reverting and redoing this step.

![](uploads/053327f784ed3be1dbe0481834c32af1/image.png){width="850"}

## (optional) Connecting with putty

The following part is optinal and can be used to test your establishted LAN-connection. In case the Jetson Nano has been set up and you don't have a external monitor, mouse and keyboard you may also use the Putty program to connect to the Jetson Nano. You will need to connect the client computer to the jetson via a LAN cable or via a USB-to-Micro-USB cable. Here we show how to connect using a LAN cabel under windows. [Here](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#setup-headless) you can find more information on how to connect via a USB-to-Micro-USB cable and information about using linux or macos.

1. Install [Putty](https://www.putty.org/)
2. Connect the client computer directly with the Jetson Nano using the LAN cable and make sure that you applied the steps for setting up the network from above.
3. For the client name use _192\.168.0.10_ (which is the IP of your jetson).

![](uploads/77a3361e16bb2872a5c71d7a4f2e9ff8/image.png){width="350"}

3. A terminal should open requiring you to login. Enter your username and then your password. If it is the first time you boot up the Jetson you will have to go through the installation setup first. There you will be able to set your username and password.

![](uploads/b9a053e5b24a659c2afe6333aa664b89/image.png){width="450"}

---

You are done with the installation now! If you followed the guide closely everything should work now. If you are still having issues, you may find help in the [Troubleshooting and FAQs](troubleshooting-and-faqs) section.

You can now proceed to the [Application Manual](application-manual) page to get the machine learning model and webserver started.