Developing the project with applicability for any assembly process in mind was one of the main drivers for the development of this project. You can read more about this decision in the [**design decisions**](design-decisions) wiki page. The idea is simple: The user should be able to build his own model for any assembly process and apply this on our project framework. This is possible because the project is designed in a modular way. To achieve this we provide an in depth manual which is split into three parts as you can read below::

1. [**Data preparation**](#data-preparation)
2. [**Model training**](#model-training)
3. [**Frontend update**](#frontend-update)

## Data preparation

### Step 1: Capture Images

How to make high quality pictures:
- Use different backgrounds
- There should be no correlation of background type and object appearance in the pictures
- Take images from different perspectives and lightning, even though this can be done in the augmentation two. Hugly differing original pictures are preferable to differing augmentations.
- 20 - 50 pictures per part /stage are usually enough if they are augmented in the next third step
- Place confusing objects which look similar to the once that should be detected and are part of the assembly process
- As there will be often hands in the captured video stream which cover parts of the objects it is recommendable to hold peaces in the picture.

### Step 2: Label Images
For labeling the images we recommend the open source tool [Cvat](https://www.cvat.ai/). It is easy to use and provides a lot of features. The annotations can be downloaded in pascal_voc format which is the format used in our project.

### Step 3: Augmentation of Images
FOr the augmentation step the project provides a prebuilt augmentation pipeline. This pipeline takes the labeled images in the pascal_voc format an applies different augmentation techniques which you can read more about in the [**design decisions**](design-decisions) wiki page.

#### Where is the augmentation pipeline?
The augmentation pipeline is located in the `DataAug > src > data >` folder. In this folder two files are located: "image augmentation.py" and "__init__.py". The former contains all functions for the data augmentation and the latter calls them in a pipeline.

#### Executing the augmentation pipeline
The images must be stored in `DataAug > data > raw` and the labels in `DataAug > data > labelling`. Then the "__init__.py" in `DataAug > src > data >` can be executed. After the creation of each data set (train, test, validation), the pipeline shows one randomly chosen picture to verify that the augmentation worked properly.

#### Adjustment augmentation pipeline
The function `to_trainvaltest()` allows for the distribution of the pictures and labels into test, validation and training data sets. The proportions can be adjusted by the parameters "val_test_size" and "val_size".

The number of modified replicas can be set in "__init__" by the parameter "factors = [15,1,1]", which corresponds to the number of replicas per image of test images, validation images and test images respectively. This default setting proved to be good for image augmentation.

The transform functions for the augmentation from the albumentations library can be manipulated in "image augmentation.py" in the function "getTransformFunction". An overview of all applicable transform functions can be found [here](https://albumentations.ai/docs/getting_started/transforms_and_targets/).

## Model training
> **IMPORTANT** Is is crucial that the labels are in the right order in the label.txt file.

The Labels need to be in the right order before the training. Please open the label.txt and order the labels in your desired order of your instructions manual. \
You can find information on how to train on custom data with the jetson-inference [here](https://github.com/dusty-nv/jetson-inference/blob/master/docs/pytorch-collect-detection.md). More detailed information can be found [here](https://github.com/dusty-nv/jetson-inference/blob/master/docs/pytorch-ssd.md). 
Make sure you have the image labels in pascal voc format.\
Inside the root directory run `sudo docker/run.sh`\
Then change the directory with `cd python/training/detection/ssd`\
Now run `python3 train_ssd.py --dataset-type=voc --data=data/YOUR_DATA_PATH --model-dir=models/MODEL_OUPUT_PATH --batch-size X --epochs 200 --workers=Y`
Make sure to replace the paths to your data and output of the model. Replace the variables for batch-size and workers according to your system power. Try higher vales if you're training on a higher end device. You can find more informations about the values [here](https://github.com/dusty-nv/jetson-inference/blob/master/docs/pytorch-ssd.md#training-the-ssd-mobilenet-model).
After the training finished run `python3 onnx_export.py --model-dir=models/MODEL_OUTPUT_PATH`. Again replace the model output path. The command will convert the best checkpoint into onnx-format, which can be used with this project.


## Frontend update
The frontend was built to be as modular as possible. This means that the frontend can be updated with a new model without changing the code. To run your new model and adapt the frontend to this new model you need to do the following steps:

### Step 1: Update the model
After the model training you will have a new onnx model. This model needs to be copied into the `models/custom` folder and named `model.onnx`. Additionally it is required that you copy the `label.txt` file into the `models/custom` folder and rename it to `model_labels.txt`. This file contains the labels of the model in the right assembly order. The order is important because the frontend reads the label.txt file, gathers the names of the components and display the labels in the order of the `model_labels.txt` file. After you have done this your folder structure should look like this:

```
models
├── Combined_Object
├── custom
│   ├── model_labels.txt
│   └── model.onnx
├── Single_Object
├── Single+Combined_Object
```	

### Step 2: Update the images
> **INFO** If the images are not loading after this step, double check the naming of the images and the `model_labels.txt` file. The names of the images and the labels in the `model_labels.txt` file need to be exactly the same.

The frontend needs the images of the components to display them in the right order. The images have to be located in the `frontend/static/images` and need to be named exactly like the components in the `model_labels.txt` file and need to be in the `.jpg` format. \
For the frontend to display the images in a good quality make sure that the images all have the same dimensions. One of our example images can be seen below. We choose a ratio of 24:31 and put the single object at the top and the current building progress on the bottom. This however depends on the model type you are choosing. The example image is based on our single model you can read more about in the [**design decisions**](design-decisions) wiki page.

<div align="center">
<img src="uploads/wiki/Kappe.jpg" width=150>
</div>

After these steps are done it is time to test the new model. To do this you need to run the `start_custom.sh` or `start_custom_jetsoncamera.sh` script in the root of the project. The first script is for running the application with a camera from the clients computer and the second script is for running with a jetson camera. After starting the application you can proceed according to the [**Application Manual**](application-manual) wiki page to test out the model performance and the user experience.