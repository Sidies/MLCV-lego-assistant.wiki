This is the Application Manual page for our assembly and disassembly assistant project. This page serves as a comprehensive guide on how to start the web application and use the assistant. The following content is included in this page:

1. [**Introduction**](#introduction)
2. [**Prerequisites**](#prerequisites)
3. [**Starting the Application**](#starting-the-application)
4. [**Connecting to the Web Interface**](#connecting-to-the-web-interface)
5. [**Using the Web Interface**](#using-the-web-interface)
6. [**Using the Assistant**](#using-the-assistant)

## Introduction

If you want to run the application you have two trained detection model options:

> For more information on why we choose to use two types of models please read through our [Design Decisions](design-decisions) page.

1. **Single object model** This model is trained to perform well on singular items. It has the best performance for detecting single Lego objects and is not capable of recognizing Lego objects that have been combined.
2. **Combined object model** This model is trained to perform well on combined Lego items. It is not capable of recognizing single Lego objects.

The web application needs a camera for its detection livestream. For this you also have two choices:

1. **Prebuild Jetson Nano camera** If the Jetson Nano device has a camera installed
2. **client computer camera** If your client computer has a camera device connected you may use this camera for the livestream.

Below you can see an image showcasing the combinations you can choose for starting the application. In the following sections we will describe how you are able to start the web application with one of the four option combinations we just described.

<div>

![](uploads/0dee95c9203c3931af96ab921adac81a/ApplicationStartup.png){width="450"}

</div>\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\## Prerequisites

> **IMPORTANT** Make sure the jetson in set up accordingling as stated in the [Installation](installation) page

For having the best experience when using the application, a litte setup is required. Please prepare a **blank background** the camera you want to use is pointed towards. This ensures that the detection model only sees the object and maybe your hand which makes it easier for the model to recognize the object you are showing it. In the image below you can see an example showing some of the recognizable objects and a blank background the camera is pointed towards.

<div>

![](uploads/ddde6c13a333fb825bda1100934f047d/20230616_125219.jpg){width="450"}

</div>After you prepared a suitable background you can now proceed to start the web application and connect to it using the client computer.

1. Connect the Jetson Nano with the client computer using a LAN cable
2. Start the Jetson Nano by connecting the power cord and wait for it to have started up
3. Next we need to open a terminal. Either use putty or open a terminal directly on the Jetson Nano (connected with a monitor)

## Cloning the project repository

> **INFO** Make sure Git is installed on the Jetson Nano

With a open terminal (using putty or directly on the Jetson) you can now proceed to set up the apllication. Clone the projects repository by execute the command inside a terminal:

```plaintext
git clone --recursive https://git.scc.kit.edu/stark/AISS_CV_Lego
```

It should now proceed to download the project repository. Wait for the download to finish. Make sure that needed packages are up to date by executing the following command:

```plaintext
sudo apt-get update
```

## Starting the Application

We provide you with four different options depending on which model type and which camera you want to use (see [Introduction](#introduction) for more information).

First you need to generate ssh-keys to be able to connect to the BackEnd. You can do so by executing:

```plaintext
cd AISS_CV_LEGO/jetson-inference/data
```

```plaintext
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -sha256 -days 365 -nodes -subj '/CN=localhost'
```

Go back to the root directory with:

```plaintext
cd ../..
```

Then you start one of the provided `.sh` files that are found in the main projects directory.

> **INFO** If you execute one of the commands for the first time, it will download some necessary data. This can take a couple of minutes, please wait until its finished.

1. If you want to start the **single object model with the build in Jetson Nano camera**:

```plaintext
./start_single_jetsoncamera.sh
```

2. If you want to start the **single object model with a client computer camera**:

```plaintext
./start_single.sh
```

3. If you want to start the **combined object model with the build in Jetson Nano camera**:

```plaintext
./start_combined_jetsoncamera.sh
```

4. If you want to start the **combined object model with a client computer camera**:

```plaintext
./start_combined.sh
```

After executing one of the mentioned files above, the webserver and the appropriate model will be started on the Jetson Nano. The terminal will first show you the process of optimizing the model following with the process of starting the webserver. If finished the terminal will continuously spit out information about the current detection process and the camera stream. Below you can see an image showing the start of the single model inside a terminal on the Jetson Nano.

<div>

![](uploads/35f877d8cb9c4bbee9a09645571f5741/single_sh.png){width="450"}

</div>\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\## Connecting to the Web Interface

After the webserver has been started, the client computer is able to connect to the web application using any browser (Chrome or Edge is recommended). To do this use the following URL: [https://192.168.0.10:8050/](https://192.168.0.10:8050/) (192.168.0.10 is the IP of your jetson)

> **INFO** The web application may also be used with the Jetson Nano directly, not using a client computer. But the livestream is not working when doing this approach. Unfortunately we have not figured out yet why the livestream is not working when using this approach.

<div>

![](uploads/cb7aa837462ae21945ee35130091a59c/image.png){width="850"}

</div>\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\## Using the Web Interface

The web application has a green button called **Start Building**. When pressing this button a new section appears including the assemble and disassemble assistant. On the right side you see a livestream. Depending on if startup method you used the camera should either be already running or you may have to select a camera to use first. For this make sure that your browser has permission to use the desired camera. After that navigate to the **Stream Controls** section and select the camera you want to use in the multi selection window. Press **Use** and the livestream should be starting.

<div>

![](uploads/ae546303de00e1ec9190c6f160d2b77d/image.png){width="850"}

</div>\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\## Using the Assistant

After you have started the assistant you may select the mode of application. You can either choose to assemble or disassemble. To change the mode change the checkbox in the **Building Controls** section.

After choosing the modus, the application is ready to assist you. The livestream is shown on the right side. It streams the current camera input. If you take one of the trained Lego objects and hold it into the camera, the livestream will display a bounding box around the object with the label is detected. On the left side of the livestream two images are displayed. The left image shows an image of the latest detected object that the camera recognized. The right image shows the object next in the assembling/disassembling process.

> **INFO** If multiple objects are recognized by the camera, the object with the highest confidence will be chosen

### Assembling with the Assistant

If your goal is to assemble, the assistant can assist you in the following way depending on the model type you have chosen:

If you choose the **combined model**:

1. If you hold the Lego model into the livestream it will recognize the parts that have been assembled yet and show you an image of the current building progress you are expected to have as the left image.
2. The right image will change according to the currently recognized building progress. The image will show you a picture of a Lego model. This Lego model contains one additional Lego component in comparison to your current building progress. It is your task to find the difference of your current Lego model to the image that is shown, find the missing Lego component and assemble it to your current Lego model.
3. After you have done the task above, hold your Lego model into the camera. The model will now recognize the progress and show you the next step.

If you choose the **single model**:

1. The left image of the assistant shows you the current assembling progress you have. The right image shows you the next step in the building chain. In the case of the single object model, only singular Lego components can be recognized. Find the object A that is shown in the left image and the object B from the right image.
2. Show the object B that is pictured in the right image to the camera. The model will recognize object B and show it as the left image. Assemble object B the best to your expert knowledge with the Lego object A.
3. A new object C will be shown as the right image. Continue with the new object from step 1.

### Disassembling with the Assistant

If your goal is to disassemble, the assistant can assist you in the following way depending on the modle type you have chosen:

If you choose the **combined model**:

1. If you hold the Lego model into the livestream it will recognize the current disassembling step and determine the next task needed for the disassembling process. The assistant will show you an image of the current progress you are expected to have as the left image.
2. The right image will change according to the currently recognized building progress. The image will show you a picture of the Lego model missing one component. It is your task to find the difference between the shown Lego model and your current Lego model and remove the missing part from it.
3. After you have done the task above, hold your Lego model into the camera. The model will now recognize the progress and show you the next step. 

If you choose the **single model**:

1. The left image of the assistant shows you the current disassembling progress you have. The right image shows you the next step in the disassembling chain. In the case of the single object model, only singular Lego components can be recognized. The assistant expects that you already have a built Lego model that you want to disassemble.
2. The right image shows you the Lego component that is next to be removed from your Lego model. It is your task to remove this component from your Lego model and hold this component into the camera.
3. The model will recognize the component and show it as the left image. You will then be shown a new Lego component as the right image. Proceed as in step 2 from here.

---

This page showed you how to use the assembling and disassembling assistant. If you encounter any issues have a look at our [Troubleshooting and FAQs](troubleshooting-and-faqs) page.