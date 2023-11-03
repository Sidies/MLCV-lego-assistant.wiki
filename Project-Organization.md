If you are seeking only an overview through the GitLab Repository, got to 'GitLab Repository'
This project follows the principles of Scrum for its overall organization and management.
- [**Time Management**](#time-management)
- [**Project Structure**](#project-structure)
- [**Overall Tasks**](#overall-tasks)
- [**Issues in Organization**](#issues-in-organization)


## Time Management

The project was initially pitched on April 21, 2023, with a deadline of August 4, 2023. By the interim presentation on June 5, 2023, we explored various frameworks and selected Nvidia Jetson Inference. By that date, we had implemented a proof of concept on the Jetson Nano, receiving initial frontend feedback on the video stream.

Throughout the project, we distributed the main tasks and iterated over their workloads in sprints. At the end of each sprint, we reviewed our progress and set goals for the next sprint. As we developed the final product, we continuously refined our prototype by identifying specific needs and finding workarounds or direct solutions for any obstacles encountered.

<div align="center">
<img src="uploads/59b76fa8e2f17f65ed584cf4bcdab049/grafik.png" width=750>
</div>

## Project Structure

The project structure is divided into specific tools and is described in the following subchapters.

### Notion
In Notion, we document the development of our current goals, plans, and obstacles throughout the project. It serves as a comprehensive repository of information, including:
- Sprints
- Meetings
- Tasks
- Milestones

### GitLab Repository
In the following there are listed the branches of our project:
- main: contains the final project results for [**Installation**](installation)
- frontend: is the development branch for the frontend solution
- DataAug: focuses on the development of the Data Augmentation Pipeline

#### Wiki
The project's [**Wiki**](Home) serves as a comprehensive guide, providing an overview of the project's motivation, addressed issues, and an in-depth exploration of the technologies used. It covers the following aspects:
1. `User guide`: Overview of all available resources and step-by-step instructions, from installing the required dependencies to setting up the Jetson Nano and interacting with the web interface.
2. `About the project`: Organization and documentation of the project

## Overall Tasks

The project encompasses several key tasks:
- Data Gathering: This involves capturing and labeling pictures and determining how to create the most effective data sources for the project.
- Image Augmentation: Developing a customized image augmentation pipeline that fulfills the project's requirements and aligns with Nvidia Jetson Inference.
- Nano Configuration: Setting up the Jetson Nano with the (pre-) trained model.
- Modelltraining: Training the pretrained model with augmented images.
- Frontend: Enhancing the user experience by providing a continuous video stream that displays detected items, offers instructions to the user, and allows users to adjust parameters.
- Presentations and Documenation: This encompasses the maintance of Notion and the Wiki following SCRUM principles, as well as the preparation for the presentation.

An example how we organized the workloads in each key task (here data augmentation):

<div align="center">
<img src="uploads/60a792303e88e2ee9769f206b27f818f/tasks_dataAug.png" width=750>
</div>

## Issues in Organization

In the following the main issues are listed
During our sprints we found out that we lacked in communication or organization occasionally:
- **Unclear task distribution**: Who has to label which image or how to work on one software project properly in Gitlab
- **Dissonant and unexpressed/-aware goals and visions of the final product**: Influenced by the more and more concrete vision of the final product and the technical limitations we developed different ideas. We simply could not implement all ideas and differed in opinion.
- **Consistent label naming/ids over all subteams/key tasks**: 
- **Overlooked requirements**: The augmentation pipeline was built on wrong assumptions in an intermediate development state
- **Requirements of hardware**: Since the software required specific hardware we were limited to access the model environment and web interface.

This list are only the paramount issues we faced. To state also the positive side of that: we can only list these organizational issues now, as we identified them and found solutions and compromises (sometimes even by voting decided) for the final product.