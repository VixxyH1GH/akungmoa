cmake_minimum_required(VERSION 3.10)
project(ff_mod_menu VERSION 2.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

include_directories(include)

add_executable(ff_mod_menu src/main.cpp)

target_link_libraries(ff_mod_menu pthread)

if(CMAKE_BUILD_TYPE STREQUAL "Release")
    set(CMAKE_CXX_FLAGS_RELEASE "-O2 -DNDEBUG")
endif()

# Install target
install(TARGETS ff_mod_menu DESTINATION bin)
