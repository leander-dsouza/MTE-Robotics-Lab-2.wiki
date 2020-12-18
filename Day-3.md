## Post Lab Exercises - Day 3

There are in a total of two tasks, however, due to time constraints, we will focusing on the first task. The description of the task is to convert a ROS image to an OpenCV image and use the subsequent image to find the location of the ball in the screen.

We would be using the `usb_cam` package to convert our laptop camera feed to a ROS Image. All the subsequent steps are self-explanatory. The masks are chosen to fit the following image in mind: (The green lid of the container)

<p align="center">
    <img src="https://user-images.githubusercontent.com/45683974/102653930-b6ef4a00-4195-11eb-96bd-d89aa7aa8011.png"/>
</p>

* Initialize the rosmaster:

       roscore

* Launch `usb_cam` to publish your laptop's camera feed into a ROS topic:

       rosrun usb_cam usb_cam_node

* Finally, execute the conversion script:

       rosrun ros_to_cv2 ros_to_cv2_img.py 

