1. update paparazzi and flash the copter
    - Branch: VRepSimOrig
    - connect groundstation to PC before powering the copter
    - run: sudo conf/system/ftdi.sh

2. start copter and groundstation

3. start ROS-node for ivy-communication
    - go to catkin workspace
    - . devel/setup.bash
    - rosrun SBE-AttrRep ivySendCopterPose

4. start CameraTracking
    - connect to finken-brain
    - ssh de-swarmbehaviour@finken-brain
    - enter password
    - export ROS_MASTER_URI=http://nest1-mobile:11311/
    - Launch camera tracking: roslaunch tracking copter

Problems that could occur:
  - CameraTracking is not available for your profile on finken-brain
    - clone it: git clone git@github.com:ovgu-FINken/CameraTracking.git
    - after that run catkin_make
  - missing homography
    - download the swarmlab_tracking repo: git clone git@github.com:ovgu-FINken/CameraTracking.git
    - after that run catkin_make
  - can´t run catkin_make (some error with CameraTracking camera_pylon appears)
    - run: export LC_ALL="C"
