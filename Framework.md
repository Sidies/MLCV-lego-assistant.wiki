# Nvidia Jetson Inference Framework
In this section, we will introduce the framework and its capabilities for our project on creating an assistant for assembling and disassembling Lego objects using computer vision on the Nvidia Jetson Nano device.

## Introduction
The Nvidia Jetson Inference Framework, available in the Github repository [here](https://github.com/dusty-nv/jetson-inference/tree/master), is a versatile tool for computer vision projects on the Nvidia Jetson Nano platform. One of the key advantages of this framework is the provision of a preconfigured Docker image, specifically designed to run on the Jetson Nano device. 
This preconfigured Docker image includes the capability to execute and train a SSD-mobilenet based computer vision model. Leveraging this pre-existing image saves us time, as we don't have to program the training process and configuration for running the model on the Jetson.

## Issues during our project
During the development of our assembly and disassembly assistant, we encountered several challenges with the Nvidia Jetson Inference Framework. While the framework presented a powerful platform for computer vision applications on the Nvidia Jetson Nano device, certain limitations and restrictions were encountered.

One significant issue we faced was the lack of detailed documentation, particularly when it came to integrating the detection model with our frontend web application. Insufficiently documented parameters made it challenging to understand the communication requirements between the detection model and the web server. As a result, we had to conduct a thorough analysis of the code base to extract the necessary detection information successfully.

Another challenge emerged during the model training process. The Jetson Nano device's limitations for training necessitated using another system. However, installing the framework on the host system proved difficult due to its strict dependencies and requirements. This hindered our ability to seamlessly transfer and iterate the model training process, leading to additional complexities.

The Nvidia Jetson Inference Framework also imposed certain restrictions on our project. As we aimed to utilize the framework "as is" without modifying its code base. One restriction was that we had to choose SSD-mobilenet as the base for our model because the frameworks train method didn't support other models like Yolo. Moreover, we were required to develop the API for the frontend directly on the Jetson device, without the support of code intellisense. The reason for this were the framework's enforced dependencies, some of which were outdated. This further complicated our development process.

Furthermore, the framework required Pascal Voc format for the annotations. Since, we did not find an augmentation library that handles this format or another library that reads and write that easily, we had to code the data preparation in the augmentation pipeline ourselves.

These were just some issues we encountered while using the framework but despite these challenges, we adapted to the framework's restrictions and found solutions to fulfill our project's requirements. The Nvidia Jetson Inference Framework remained an integral part of our project, serving as the backbone for handling our model in the backend.
