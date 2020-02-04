# Tuto ROS - Running, publishing and recording camera footage

### Requirements
In order to do this tutorial you need to install two packages (cv_camera & image_view) with these commands:

### 
    sudo apt-get install ros-melodic-cv-camera
    sudo apt-get install ros-melodic-image-view

### 1. Open a terminal and start ros compilation
    roscore

###  2. Open a new terminal to make the publisher (publish the images from the camera)
    rosrun cv_camera cv_camera_node

###  3. Open a new terminal to make the subscriber (to see the camera images on your screen)
    rosrun image_view image_view image:=/cv_camera/image_raw

### 4. Open a new terminal to make the saver (place you in the folder where you want the images to be saved)
    rosrun image_view image_saver image:=/cv_camera/image_raw

### 5. Overwrite image (place you in the folder where you want the image to be saved & overwrited)
    rosrun image_view image_saver image:=/cv_camera/image_raw _filename_format:=camera.jpg
