cmake_minimum_required(VERSION 3.15)
project(openGLprojekt)

set(CMAKE_CXX_STANDARD 17)

#GLFW in lib/glfw
add_subdirectory(lib/glfw)

#GLAD in lib/glad
add_library(glad lib/glad/src/glad.c)
target_include_directories(glad PUBLIC lib/glad/include)


#Die Anwendung
add_executable(openGLApp src/main.cpp)

target_link_libraries(openGLApp PRIVATE glfw glad )
target_include_directories(openGLApp PRIVATE lib/glad/include)