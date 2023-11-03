This page is designed to showcase the capabilities of the project's assistant. Our intention with this page is to provide you with a hands-on demonstration that delves into the project's functionality. This will be achieved through a step-by-step walkthrough, illustrating the process of launching both the frontend and backend, and effectively engaging with the assistant. To enhance your understanding, we've included informative videos capturing each stage, along with accompanying explanations that can be found below.

> **IMPORTANT** If you want to run our project by yourself we dedicated a whole [**Application Manual**](application-manual) to this topic. Please follow the instructions there to get started.

# Startup with Putty
<div align="center">
<img src="uploads/demonstration/startup.jpg" width=550>
</div>
We want to assemble a lego object. The projects assistant should help us with this task. First we need a computer that we connect with the Jetson Nano using a ethernet cable. In the image above you can see the Jetson Nano directly connected to a windows 11 client computer. The Lego object to be assembled lies on the left side of the image. Our next step is now to connect from the client computer to the Jetson Nano to start the projects startup script which runs the frontend and backend.
<div align=center>
![Putty_startup](assets/13236803/d4656d16-e8e1-4939-b9b5-3375591dbb69){width="600"}
</div>
https://github.com/Sidies/MLCV-lego-assistant/assets/13236803/d4656d16-e8e1-4939-b9b5-3375591dbb69
To connect to the Jetson Nano we use a program called [Putty](https://www.putty.org). In the video above you can see the process we used for the connection. For the connection we use the IP-address that we configured in the [installation][installation] guide and the username: `aiss` with the password: `123456`. After the connection is established we start the startup script for the single model with the prebuilt Jetson CSI camera. (read more about the single and combined model of the project here: [design decisions](design-decisions)) The following commands were used:
```
cd ./AISS-Project
./start_single_jetsoncamera.sh
```
After inputting these commands the startup takes some time for initialization. After the initialization is finished the frontend and backend are started and the assistant is ready to use.

# Using the Assistant
> **INFO** It is not our intended mode of operation for the user to assemble or dismantle the object in front of the camera. In this demonstration it is only done for showcase, because we did not want to use a second camera.

<div align=center>
![Assembling](uploads/demonstration/usage_single_assemble.mp4){width="600"}
</div>
After the startup is finished we can start using the assistant. In the video above you can see the process of assembling the lego object. The assistant is started by pressing the `Start Building` button in the web page. After the assistant is started we can start assembling the lego object. The assistant tells us what part to show next to the camera and how the parts should be assembled. 
 
&nbsp;

<div align=center>
![Dismantling](uploads/demonstration/usage_single_dismantle.mp4){width="600"}
</div>
If we assembled the lego object we can also dismantle it. For this we have to go into the building control section and uncheck the `Assemble` checkbox. After that the assistant will switch is modus and tell us which part to remove next.

&nbsp;

-----------------
This page showed you a demonstration of the assembling and dismantling process of the Lego object. If you would like to try it yourself, please follow the instructions in the [application manual](application-manual). 