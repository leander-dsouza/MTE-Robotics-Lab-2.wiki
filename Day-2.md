## Post Lab Exercises - Day 2

Here we are given two tasks namely, creating a custom two-wheeled differential drive robot equipped with a castor wheel, and simulating a 3 DoF robotic arm with a gripper.

The above tasks are directly mentioned in the References and the following is just a clean compilation of the same:

### Differential Drive Robot (DDRobot)

You need to teleoperate the joints in Gazebo using the Joints tab and applying an equivalent decent amount of force in both wheels, whereas in RViz you can do the same, using the Joint State Publisher GUI.

* Launch `ddrobot` in Gazebo:

      roslaunch autorickshaw ddrobot_gazebo.launch 

* Launch `ddrobot` in RViz:

      roslaunch autorickshaw ddrobot_rviz.launch

### Revolute-Revolute Manipulator Bot (RRBot)

* Launch `rrbot` in Gazebo:

      roslaunch manipulator rrbot_gazebo.launch

* For publishing the joint angles using the `/command` topic, you need to execute the `control.launch` file in order to define the PID controllers of the revolute and gripper joints.

      roslaunch manipulator rrbot_control.launch

* To manipulate the joints using the Joint Publisher GUI, launch RViz in a separate terminal tab:

      roslaunch manipulator rrbot_rviz.launch


### References:

* [Carol Fairchild, Thomas L. Harman - ROS Robotics By Example-Packt Publishing (2016)](https://github.com/leander-dsouza/MTE-Robotics-Lab-2/raw/main/Lab_Manual/References/Carol%20Fairchild%2C%20Thomas%20L.%20Harman%20-%20ROS%20Robotics%20By%20Example-Packt%20Publishing%20(2016).pdf)

 








