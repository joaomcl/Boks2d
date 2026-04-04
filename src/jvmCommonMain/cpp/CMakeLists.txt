cmake_minimum_required(VERSION 3.22)
project(boks2d_jni C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Box2D directory (passed from Gradle)
if(NOT DEFINED BOX2D_DIR)
    message(FATAL_ERROR "BOX2D_DIR must be defined")
endif()

# Find JNI - Android NDK provides its own JNI headers
if(ANDROID)
    # Android NDK includes JNI headers automatically
    set(JNI_INCLUDE_DIRS "")
else()
    find_package(JNI REQUIRED)
endif()

# Build Box2D as static library
set(BUILD_SHARED_LIBS OFF CACHE BOOL "" FORCE)
set(BOX2D_BUILD_UNIT_TESTS OFF CACHE BOOL "" FORCE)
set(BOX2D_BUILD_TESTBED OFF CACHE BOOL "" FORCE)
set(BOX2D_SAMPLES OFF CACHE BOOL "" FORCE)
add_subdirectory(${BOX2D_DIR} box2d-build)

# JNI wrapper shared library
add_library(boks2d SHARED
    boks2d_world.cpp
    boks2d_body.cpp
    boks2d_shapes.cpp
    boks2d_joints.cpp
    boks2d_geometry.cpp
)

target_include_directories(boks2d PRIVATE
    ${JNI_INCLUDE_DIRS}
    ${BOX2D_DIR}/include
)

target_link_libraries(boks2d PRIVATE
    box2d
)

# Android-specific: link with log library and align ELF for 16 KB page sizes
if(ANDROID)
    target_link_libraries(boks2d PRIVATE log)
    target_link_options(boks2d PRIVATE "-Wl,-z,max-page-size=16384")
endif()

# Platform-specific settings
if(APPLE)
    set_target_properties(boks2d PROPERTIES
        PREFIX "lib"
        SUFFIX ".dylib"
    )
elseif(UNIX)
    set_target_properties(boks2d PROPERTIES
        PREFIX "lib"
        SUFFIX ".so"
    )
elseif(WIN32)
    set_target_properties(boks2d PROPERTIES
        PREFIX ""
        SUFFIX ".dll"
    )
endif()
