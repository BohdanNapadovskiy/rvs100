cmake_minimum_required(VERSION 3.25)
project(RVS100 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# TODO: find_package(Boost / Qt6 / SQLite3 / nlohmann_json / spdlog / GTest)
# TODO: add_library(core ...) з src/{transport,protocol,parser,model,storage}

add_subdirectory(emulator)
add_subdirectory(connector)

enable_testing()
# TODO: add_subdirectory(tests)
