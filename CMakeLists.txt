cmake_minimum_required(VERSION 3.5)

project(QtPluginDemo)

set(CMAKE_CXX_STANDARD 14)

# Add source files
add_executable(QtPluginDemo src/main.cpp src/modulemanager.cpp)

# Include directories
include_directories(src)

# Add plugins
add_subdirectory(plugins/module1)
add_subdirectory(plugins/module2)
add_subdirectory(plugins/module3)
