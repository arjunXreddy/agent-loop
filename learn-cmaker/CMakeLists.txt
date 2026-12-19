cmake_minimum_required(VERSION 3.20)

project(Calculator LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)

add_executable(calculator
    main.cpp
    calculator.cpp
)