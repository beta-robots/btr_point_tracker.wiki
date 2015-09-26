This package implements a tracker of visual point features. It's based on <a href="http://docs.opencv.org/modules/features2d/doc/features2d.html" target="_blank"> OpenCV feature2d framework</a> (detectors, description extractors and matchers). It can use ORB or BRISK features. Tracks are published in a single timestamped message, as an array of (x,y) image locations, as well as the corresponding Id for each of them.

![point_tracker_node.png"](http://www.beta-robots.com/gitHubImgs/point_tracker_node.png)

### Required library dependencies
* [ROS](http://www.ros.org) Indigo Release, 
* [OpenCV](http://opencv.org/) (Included in ROS distribution).

### Getting the code
Move to your catkin_workspace/src and clone the btr-ros-pkg repository there:
```shell
$ roscd
$ cd ../src
$ git clone https://github.com/beta-robots/btr-point-tracker.git
```

### Building the ROS package
Setup your ROS environment (if not set up before):
```shell
$ roscd
$ source ./setup.sh
```
Move to workspace root directory and make the package:
```shell
$ cd ..  
$ catkin_make --only-pkg-with-deps btr_point_tracker
```

### ROS node configuration
Configuration through a *.yaml file, with the following parameters ( which are mainly inherited from the [opencv features2D framework](http://docs.opencv.org/modules/features2d/doc/features2d.html) ):
* verbose_mode: Sets verbose execution.
* min_features: Minimum number of features, used by ORB detector [#].
* max_correspondence_dist: Maximum distance considered between two consecutive corresponding feature points [pixels].
* feature_type: Type of feature. (2:ORB, 3:BRISK")

### Node execution
Set an environment vatiable called ROBOT to call the launch file and allow topic naming in a common namespace
```shell
export ROBOT=myRobot 
```
A launch file is ready to start the point tracker from a rosbag file. Edit this launch file to put your target rosbag file name. 
Then execute with:
```shell
$ roslaunch btr_point_tracker btr_point_tracker_from_bag.launch
```

### Published topics
* /myRobot/btr_point_tracker_node/image_out: input image with tracks marked on it.
* /myRobot/btr_point_tracker_node/circle_set: set of current tracks, with time stamp. For each track the message contains current pixel location and track ID. 

### Building the library
You can also build the point tracker API as a library, fully independent of ROS. This library can be then installed and used in your application through cmake FIND_PACKAGE call, as usually done with other libraries. To do so ...
```shell
TO DO !!!
```



### Contact 
You can report bugs, ask questions or just comment, by mailing to devel [AT] beta-robots.com
