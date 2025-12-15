cmake_minimum_required(VERSION 3.20)
project(app1 LANGUAGES CXX)


add_subdirectory(external/appcommon)


add_executable(app1
src/main.cpp
)


set_target_properties(app1 PROPERTIES
CXX_STANDARD 17
CXX_STANDARD_REQUIRED YES
)


target_link_libraries(app1
PRIVATE appcommon
)