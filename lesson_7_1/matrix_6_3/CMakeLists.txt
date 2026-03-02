cmake_minimum_required(VERSION 3.10)
project(
    Matrix
    VERSION 0.0.1
    DESCRIPTION "matrixlib"
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_BUILD_TYPE Debug)

# Определяем список исходников (пути относительно корня проекта)
set(target_sources
    src/Matrix.cpp
    src/matrix.h

    src/export.h


    src/c/c_api.h
    src/c/c_api.cpp
)

add_library(static-matrixlib STATIC ${target_sources})

# Добавляем директории для поиска заголовочных файлов
target_include_directories(static-matrixlib PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
    $<BUILD_INTERFACE:${CMAKE_SOURCE_DIR}>
)