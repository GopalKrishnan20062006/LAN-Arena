cmake_minimum_required(VERSION 3.16)

project(LANArena)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include_directories(include)

add_executable(host
    src/host/main.cpp
)

add_executable(client
    src/client/main.cpp)
