cmake_minimum_required(VERSION 3.15)
project(poker LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 23)


add_executable(poker
    src/main.cpp
)

target_include_directories(poker PRIVATE include)