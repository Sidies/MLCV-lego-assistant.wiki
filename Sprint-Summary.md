### Sprint 1:

Sprint 1 ran from May 8th to May 19th, 2023. The primary goal of this sprint was to establish the project environment and familiarize each team member with the [Hello AI World repository](https://github.com/dusty-nv/jetson-inference) from Nvidia which would later become the framework for the model deployment and training. For this decision the team took a throughout discussion on the different approaches the project could take. Marco proposed a timeline for the project which involved building the backend from scratch which would mean that we would have to later come up with a solution for deployment on the Jetson Nano. Leonard proposed to use the Hello AI World repository from Nvidia which would mean that we would have to adapt our project to the repository but the deployment on the Jetson Nano would likely become easier. After a discussion the team decided to use the Hello AI World repository with the focus from the start to prepare the Jetson Nano in parallel to the development of the frontend and backend.

Marco took charge of structuring the Notion workspace, while Leonard focused on capturing initial images using the Jetson Nano and testing the Hello AI World repository on the platform. Paul and Anton were responsible for maintaining the Notion workspace. During the sprint, the team held discussions and formulated a roadmap. Tasks for the sprint included setting up documentation in Notion, creating a folder structure in Git, and evaluating various Convolutional Neural Network (CNN) frameworks. Additionally, a timeline was devised leading up to the interim presentation.

### Sprint 2:

Sprint 2 took place from May 19th to May 26th, 2023. The sprint initiated with a review of the outcomes from the previous sprint. The project environment including git and python was successfully configured on all development devices, and research on the project's future direction was completed. Although the display output of the Jetson Nano was operational when directly connected with a mouse and monitor, issues concerning configuration and accessibility remained.

Tasks for this sprint encompassed image gathering by Paul, training a first prototype model on a fruit based dataset by Leonard, and augmentation pipeline implementation by Patrick and Anton. Paul and Patrick also started to look into handling image labeling. Leonard's responsibility included configuring Imagenet on the Jetson device. Marco concentrated on developing a user interaction website, which would establish a connection with the Jetson web server.

### Sprint 3:

Sprint 3 took place from May 26 to June 2, 2023. The sprint commenced with a discussion of the results of the last sprint. The familiarization with image augmentation techniques worked well. Different augmentation methods were used and compared. The train/test split for the data augmentation was also discussed. The Jetson Nano configuration was still ongoing. One particular issue Marco and Leonard tried to figure out was the direct connection of the Jetson Nano to a second computer with the help of a Micro USB cable.

The tasks included adjustments to the augmentation pipeline, label unification, and Jetson Nano configuration progress. Model testing and evaluation took place. Paul focused on generating new images and, alongside Patrick, was responsible for labeling images. Marco and Leonard aimed to establish a LAN and a Micro USB connection between the Jetson Nano and the client computer. Research on augmentations continued, alongside the tasks of achieving web server and detection demos. The team aimed to define user interaction through the website as well.

### Sprint 4:

Sprint 4 occurred from June 2nd to June 9th, 2023. The sprint began with a review of the preceding sprint's achievements. The successful establishment of the web server's configuration for the connection of a external client computer was a major milestone. However, the execution of a custom model remained a challenge. Completion of image labeling for three components was achieved.

This sprint tasked Anton and Patrick with implementing augmentation techniques. Paul was responsible for identifying Lego serial numbers and generating images. Leonard's role involved getting the Nvidia Image Detection Demo operational on the Jetson Nano. Marco focused on getting the web server connection established to the Jetson Nano using a LAN cable.

### Sprint 5:

Sprint 5 took place from June 9th to June 16th, 2023. The sprint initiated with a review of the previous outcomes. Reconfiguration of the Jetson Nano and adjustments to the augmentation pipeline were the focus.

Anton revised the pipeline, Paul created new images, and Patrick continued augmentations. Marco's responsibility centered around website enhancement, while Leonard reconfigured the Jetson Nano to solve issues regarding the model training and deployment.

### Sprint 6:

Sprint 6 ran from June 16 to June 23, 2023. The sprint started with discussions on the previous outcomes. Augmentation techniques were refined to avoid compromising data independence. This included a discussion on how the train/test split should be done. One important thing was to not use augmentation techniques on the test set and making sure no testing data would slip into the training data otherwise the independence would no longer be given. Furthermore the Jetson Nano configuration was successfully completed. A major milestone was the successful deployment of a custom model on the Jetson Nano.

Paul continued image generation, Anton focused on pipeline adjustments, Patrick handled labeling, Leonard and Marco worked on getting the custom model deployed on the Jetson Nano. From now one the iterative model training approach started. The goal was for each following sprint to train and test a new model, discuss and compare its results.

### Sprint 7:

Sprint 7 occurred from June 23rd to June 30th, 2023. The sprint initiated with a review of the preceding sprint's achievements. The model's accuracy in recognizing parts had improved. Challenges in labeling and augmentation were addressed, and the data structure underwent fine-tuning. Efforts were directed towards clear image generation for frontend display and defining the assembly sequence. Composite part images were captured for better results. User interface interactions and assembly instructions were highlighted in the team meeting.

To this date the model was trained with single and combined parts. But the performance of the composite parts was bad. Therefore challenges with composite parts were discussed. The result of the discussion was to split the training process into two kinds of models. One model that would be trained only on single parts and one model that would be trained on composite parts. (have a look into [design decisions](design-decision) for more information about why this decision was made)

### Sprint 8:

Sprint 8 took place from July 1st to July 7th, 2023. Because team members only had limited time this week, no sprint meeting took place.

Model training with new images and evaluation was performed by Leonard. The new model was evaluated and new parts where included. The tasks also included documentation of [project organization](project-organization) by Anton, new image creation by Paul and Anton, and optimization of the website and its design by Marco. Slides for the final presentation were also worked on.

### Sprint 9:

Sprint 9 occurred from July 7th to July 14th, 2023. The sprint initiated with a review of the preceding sprint's outcomes. Model retraining using new parts led to improved results. Documentation efforts involved a project organization overview, [Design Decision](design-decision) chapter by Leonard and Patrick, [FAQ](troubleshooting) contributions by all, and [Installation](Installation) chapter by Leonard and Marco. A PowerPoint presentation was also prepared for the final presentation.

### Sprint 10:

The sprint took place from July 14th to July 21st, 2023. It began with a review of the previously developed wiki. During this sprint, Marco assumed the responsibility of crafting the [Framework](framework) chapter for the documentation. Furthermore, an elucidation of the two models employed had to be incorporated into the documentation. Additionally efforts were directed into creating a wiki page which would explain how to apply this project to other kind of assembling tasks in the [build you own model](build-your-own-model) wiki page. Marco also created a [application manual](application-manual) which should explain the use case and usage of the assistant by the user in different scenarios. 

Additionally, efforts were directed towards crafting the presentation slides for the final presentation.

### Sprint 11:

The sprint ran from July 21st to July 28th, 2023. It began with a discussion of the outcomes from the previous sprint. The wiki had been mostly completed by this point. The objective of this sprint was to finalize the slides for the final presentation. Marco worked on refining the code base and implementing some of the last team feedback into the frontend for optimizing the user experience.

### Sprint 12:

The final sprint started after the final presentation until the delivery of the final report. Further efforts were done by the team to finalize the wiki and notion pages. Patrick and Marco worked on the [sprint summary](sprint-summary) page while Leonard focused on introducing the presentations diagrams into the design decisions page. Paul translated the Notion report from German to English. A further need arised for a [demonstration page](demonstration-of-the-assistant) which would includes a video demonstration on how the assistant could be used by a user to accomplish the assembly task of creating the Lego model. Marco took charge of the creating of this task.