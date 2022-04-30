# Language Specific Styling
## C++ and [C-Family Programming Languages](https://en.wikipedia.org/wiki/List_of_C-family_programming_languages)
Fortunately, ROS provides a [wonderful guide on code quality for C++](http://wiki.ros.org/CppStyleGuide). It is recommended to take a look at this doc first as it provides many tips/styling specific to ROS. However, there are some sections in the ROS doc that are not applicable or advised for our project. For these gray areas, please instead see the [Google C++ style guide](https://google.github.io/styleguide/cppguide.html). The [ROS C++ doc](http://wiki.ros.org/CppStyleGuide) seems to take inspiration from Google’s style guide.

Formatting for all [C-family programming languages](https://en.wikipedia.org/wiki/List_of_C-family_programming_languages) in AMP's code base are handled by [`clang-format`](https://clang.llvm.org/docs/ClangFormat.html).

## Python
ROS also has a [guide on code quality for Python](http://wiki.ros.org/PyStyleGuide) but it is not nearly as complete and robust as the C++ code style doc. My best advice is to take a look at the C++ docs above. [Google’s Python Style Guide](https://google.github.io/styleguide/pyguide.html) is also a good reference.

Google's [`yapf`](https://github.com/google/yapf) is the formatter in AMP's code base.