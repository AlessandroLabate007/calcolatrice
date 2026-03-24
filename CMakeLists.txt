cmake_minimum_required(VERSION 3.28)
project(calcolatrice C)

set(CMAKE_C_STANDARD 11)

add_executable(calcolatrice main.c
        operazioni.h
        operazioni.c)
