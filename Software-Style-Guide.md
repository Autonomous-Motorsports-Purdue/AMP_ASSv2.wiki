# Intro
In a large code base, it is crucial for all of it to follow a consistent format and style in order to maintain readability. Everyone writes code differently, and it is not reasonable to expect everyone in a large team to code the same way. In order to tackle this issue, this code-base has a pre-commit hook, and workflow, which takes care of standardized formatting.

# Language Specific Styling
## C++ and [C-Family Programming Languages](https://en.wikipedia.org/wiki/List_of_C-family_programming_languages)
Fortunately, ROS provides a [wonderful guide on code quality for C++](http://wiki.ros.org/CppStyleGuide). It is recommended to take a look at this doc first as it provides many tips/styling specific to ROS. However, there are some sections in the ROS doc that are not applicable or advised for our project. For these gray areas, please instead see the [Google C++ style guide](https://google.github.io/styleguide/cppguide.html). The [ROS C++ doc](http://wiki.ros.org/CppStyleGuide) seems to take inspiration from Google’s style guide.

Formatting for all [C-family programming languages](https://en.wikipedia.org/wiki/List_of_C-family_programming_languages) in AMP's code base are handled by [`clang-format`](https://clang.llvm.org/docs/ClangFormat.html).

## Python
ROS also has a [guide on code quality for Python](http://wiki.ros.org/PyStyleGuide) but it is not nearly as complete and robust as the C++ code style doc. My best advice is to take a look at the C++ docs above. [Google’s Python Style Guide](https://google.github.io/styleguide/pyguide.html) is also a good reference. 

Google's [`yapf`](https://github.com/google/yapf) is the formatter in AMP's code base.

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
