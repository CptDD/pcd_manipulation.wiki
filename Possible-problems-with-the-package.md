# What might go wrong during build, running the code?

* ## Srv, message generation header related problems

A simple solution is to modify the CMakeLists.txt file of the package by adding a dependency to the specific message, srv, etc.

This can be carried out by
**add_dependencies(your_node_name ${PROJECT_NAME}_generate_messages_cpp)**

You can find more on that [here](https://answers.ros.org/question/185660/how-to-include-header-file-generated-by-catkin-srv/).