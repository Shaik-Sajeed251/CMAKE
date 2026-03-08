cmake_minimum_required(VERSION 3.28.3)
project("Hello")

include_directories(mylib)

add_executable(Addition main.cpp )
target_link_libraries(Addition calc)

add_subdirectory(mylib)