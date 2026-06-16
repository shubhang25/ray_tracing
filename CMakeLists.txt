cmake_minimum_required(VERSION 4.2)
project(ray_tracing)

set(CMAKE_CXX_STANDARD 20)

add_executable(ray_tracing main.cpp
        vec3.h
        color.h
        ray.h)
