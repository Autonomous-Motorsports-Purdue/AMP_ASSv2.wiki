# Intro
TODO

# Language Specific Style
## C++
Fortunately, ROS provides a [wonderful guide on code quality for C++](http://wiki.ros.org/CppStyleGuide). I would recommend looking at this doc first as it provides many tips/styling specific to ROS.

However, I think there are some sections in this ROS doc that are not applicable or advised for our project. These include: 
* Documentation
* ???

For these sections, please instead see the [Google C++ style guide](https://google.github.io/styleguide/cppguide.html). The [ROS C++ doc](http://wiki.ros.org/CppStyleGuide) seems to take inspiration from Google’s style guide.

## Python
ROS also has a [guide on code quality for Python](http://wiki.ros.org/PyStyleGuide) but it is not nearly as complete and robust as the C++ code style doc. My best advice is to take a look at the C++ docs above. 

[Google’s Python Style Guide](https://google.github.io/styleguide/pyguide.html) is also a good reference. 

... linting ([pylint](https://www.pylint.org/)).

# Directory Structure
[REP 128 - Catkin Workspace Layout](https://www.ros.org/reps/rep-0128.html)

# Logging
TODO (Issue #10): Populate this.

# Documentation
## External Documents
TODO

## Commenting
TODO

# Testing
TODO(Issue #1): Please refactor this section HEAVILY. Feel free to use from what is already here but this needs a complete overhaul.

## Simulation
[RViz](http://wiki.ros.org/rviz)
https://www.stereolabs.com/docs/ros/rviz/ 
[Gazebo + ROS](http://gazebosim.org/tutorials?tut=ros_overview)

## Unit Testing
TODO

In addition to simulation testing, writing unit tests is important for a few reasons:
* Validates the code is doing what you want it to
* Forces you to break up the code into logical parts (i.e. Single responsibility principle)
* Serves as a great form of documentation for the code you have tests for.
* Ensures that changes in the future don’t break the code in case it looks like it works in simulation

ROS Unit Testing Guides
* C++: http://wiki.ros.org/CppStyleGuide#Testing 
* Python: None yet :( 

In addition, we recommend reading the chapters “Testing Overview” and “Unit Testing” from the book “Software engineering at Google”. The book is available as an e-copy through the Purdue library.
