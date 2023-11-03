This page is about the design decisions we made during the development process. Technical issues on the one hand and desired functionalities of the final product on the other hand were the main drivers for our design decisions. 

This page is structured into the following parts:
1. [**Applicability**](#applicability)
2. [**Iterative development**](#iterative-development)
3. [**Building blocks of the project**](#building-blocks)
4. [**Data preparation**](#data-preparation)
5. [**Model development**](#model)
6. [**User experience**](#user-experience)

## Applicability
From the start of the project our team was aware that our project should be viewed as a prove of concept. We wanted to make sure that the project is applicable to other use cases and can be extended to other tasks. This design decision is what drove large parts of our project in making sure that the project is as modular as possible. We prepared a whole wiki page for this topic which describes in detail on how each part of our project can be extended to other use cases. You can find the page [**here**](build-your-own-model).

## Iterative development
We decided to develop our project in an iterative way. This design decision was made because we wanted to make sure that we are on the right track and that we are not wasting time on a wrong approach. This design decision was also made because we wanted to make sure that we are able to deliver a working product at the end of the project. \
As stated in the [**project organization**](project-organization) wiki page, we followed a modified scrum approach. We had a weekly sprint meeting where we review the last sprint and planned the tasks for the next week. The iterative approach was incorporated in the weekly sprints. The iterative approach can be seen in the image below. Each week new images were created and the model was trained with the new images. The model was then deployed on the current version of the frontend and tested for performance and user experience. The results of the tests were then used to plan the next sprint. This approach was used until the end of the project.

<div align="center">
<img src="uploads/wiki/iterative.png" width=550>
</div>

## Building blocks
Our system consists of a Frontend and Backend, which are depolyed on the jetson nano. The Frontend runs on a Webserver and the backend was built with the Nvidia Jetson Inference Framework that deploys our Machine learning model. An external client computer is able to connect via the FrontEnd and interacts with the assistant over a webpage. The Frontend sends the livestream data to the backend, which in turn answers with the detection information

<div align="center">
<img src="uploads/b49116fec2ea1d3c6db666a96327bb1e/image.png" width=550>
</div>

## Data preparation
One of the main tasks for our project is the training of a machine learning model. The most crucial part for a good performing model is the data that is used for the training process. Therefore we put a lot of effort into the data preparation. One of our decisions was to split our team of five people into a group of three people dedicated to the data preparation and collection. The other two people were responsible for the model development and the user experience. This decision was made because we wanted to make sure that the data is prepared in the best way possible for the training process. The data preparation was split into three parts: Capturing images, labelling and data augmentation and preparation.

#### Capturing images
For our data collection we prepared a collection of advises that are listed in [**Build your own model**](build-your-own-model) under `Data preparation > Step 1: Capture Images`. For our whole data collection process we followed these advises. 

#### Labelling
After the data collection the data needed to be labeled for the training process of the ML model. For this we chose to label the data with bounding boxes, as you may see in the image below, with the help of the open source tool [CVAT](https://app.cvat.ai/). We chose this tool because it is open source and it is easy to use. For more information about the labelling process go to [**Build your own model**](build-your-own-model) and the subchapter `Data preparation > Step 2: Label Images`. \
The annotations were then exported in Pascal Voc format as this is a requirement for the mobilenet v1 model that is used in the training process of the Nvidia Jetson Inference framework.

<div align="center">
<img src="uploads/fe7535a82d8fe824476469dce74d7e8b/CVAT_example.png" width=550>
</div>

#### Data augmentation and preparation
After the labeling process of the images, we prepared a augmentation pipeline to augment the data and prepare it for the training process. The functional scope of the augmentation pipeline is limited to the required needs for the framework. It can
- read and write only xml formatted annotations in Pascal_Voc with single or multiple rectangle bounding boxes.
- divide the data into a test, train and validation set.
- provide the output data in the required folder structure for model training in the Nvidia framework we used.
- resize the images to reduce memory storage and for a paramount reason: We chose to resize the images uniformly to 300x300 as it is recommended and the size of the Pascal Voc dataset which was the example used to train mobilenet v1.
- be adjusted to needs in subsequent projects. For a guide how to do so, go to [**Build your own model**](build-your-own-model) and the subchapter `Adjustment augmentation pipeline`. For instance, the transform function of the images can be changed easily for individual purposes.

##### Augmentation transforms
We used several augmentation transforms, which were recommended for object detections in images. We testet the parameters for the manipulation degree so that we could barely detect the objects on the images with our eyes:
- RandomCrop(height=244, width=244)
- HorizontalFlip(p=0.5)
- VerticalFlip(p=0.5)
- Rotate(limit=20,p=0.5)
- RandomFog(fog_coef_lower=0.1, fog_coef_upper=0.5,alpha_coef=0.05,p=0.5)
- GaussianBlur(p=0.25)
- PixelDropout (dropout_prob=0.02, drop_value=0, p=0.8)
- PixelDropout (dropout_prob=0.15, drop_value=0, p=0.1)
- RandomBrightnessContrast(brightness_limit=0.3, contrast_limit=0.2,p=0.8)

More details how to use the augmentation pipeline can be found here: [**Build your own model**](build-your-own-model)

## Model
The augmented and labeled images were used for the model training process. Each sprint a new model was trained which resulted in multiple versions of the model. At one point in the development process we decided to split up the model training into two different models. The combined and the single object models which you can read more about below.

### Model Selection
Since there exist already abundant pretrained models for object detection in images which are already proved to be robust and good performing, we decided to deploy a pretrained model instead of training a model from scratch. We chose the SSD-Mobilenet v1 model as it is a good trade-off between performance and speed and with the help of the Nvidia Jetson Inference framework, works perfectly with the Jetson Nano. 

For a better final performance in the environment of the Jetson Nano we decided to use official NVIDIA [jetson-inference](https://github.com/dusty-nv/jetson-inference) project. This allowed us to use SSD-Mobilenet as a basis and to adjust the model to the architecture of the Jetson Nano.

### Training two different models
Early in our development cycle we trained one model to detect single lego-objects and combined lego-objects. This later proved to be difficult as this resulted in an overall bad performance. The reason for this is that the model was not able to distinguish between single and combined objects. It was confused when multiple parts were combined in one object. It struggled to detect the combined version and rather detected the single parts. Therefore we decided to train two different models. One model was trained for the detection of only single lego-objects. The other model was trained for the detection of only combined lego-objects. As result we had the best performance and confidence with single objects. The combined object model was not as good in performance as the single object model but it was still good enough to be used as a choice in the final product. The main reason for the lower performance of the combined object model was the small difference in parts between different trained objects. For example in the image below a case can be seen, where only one small part is different between the two objects. This small difference was enough to confuse the model and to detect the wrong object.

<div align="center">
<img src="uploads/wiki/small_difference.png" width=550>
</div>

## User experience
The user experience was a crucial part of our project from the very start. For our building assistant we wanted to create a user interface that is easy to use and that guides the user through the process. The user interface was developed in an iterative process. We started with a simple interface that was used for the first tests of the model. After the first tests we added more features to the interface to improve the user experience. The final version of the interface can be seen in the image below.

<div align="center">
<img src="uploads/frontend/webpage.png" width=850>
</div>

### Development of the frontend
The frontend is located in the `frontend` folder. The frontend is a web interface which is based on [**Flask**](https://flask.palletsprojects.com/en/1.1.x/), [**Javascript**](https://www.javascript.com/) and [**HTML**](https://html.com/). It is deployed on a webserver that is run in parallel to the docker container that is providing the machine learning model. Both communicate to each other using [**REST**](https://restfulapi.net/) calls.


### Web interface
> **INFO** a in depth guide on how to use the web interface can be found in the [**Application Manual**](application-manual) wiki page. 

The web interface is intended to communicate the assembly manual to the user. For the development of this interface multiple design decisions took place which are described in the following. 

<div align="center">
<img src="uploads/wiki/frontend_decisions.png" width=550>
</div>

The main task of the web interface is to display the assembly manual to the user. To accomplish this the interface will display to kinds of images to the user which can be seen in the "Instruction" part of the graphic above. The left image should display the user the current assembling process while the right image should give the user instructions on how to assemble the parts to get to the next assembling process. Another task for the web interface is to give the user feedback on the current detection process. This is done using a livestream which shows bounding boxes around the detected objects for the user. The livestream can be seen in the "Feedback" part of the graphic above. Lastly the "Settings" part solves the problem of different lighting conditions and environments the user might want to use the building assistant in. The user can change the detection confidence threshold to a value that fits the current environment.
A image of the whole building assistant that is running on the web interface can be seen below.

<div align="center">
<img src="uploads/frontend/assistant_motor.png" width=550>
</div>

After the first iterations of the model with a prototype of the web interface we observed overcrowded bounding boxes in the images. For this reason, we fine tuned the detection parameters and even implemented a section for the user to change the detection settings on the fly. You can see an image of this implementation below. This is necessary because the detection confidence of the model is dependent on the environment and the lighting conditions. The user can change the detection confidence threshold to a value that fits the current environment. 

<div align="center">
<img src="uploads/wiki/detection.png" width=450>
</div>

During the development further fine tuning decision had to be made. For instance one critical issue we encountered was the detection of random parts the model sometimes made. Basically the model detected parts that were in the environment but not part of the building manual. This detections would sometimes happen for a relative short time and then disappear again. But for each detection the model would communicate this to the web interface and the assistant would update to a new step even though it shouldn't have. To solve this we implemented a detection counter. The detection counter counts the number of detections of the same object. If the counter reaches a certain threshold the object is considered to be detected. This solved the problem of random detections and improved the user experience.
