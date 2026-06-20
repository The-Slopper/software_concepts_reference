# Software Concepts - (c) 2026 Example Org - MIT License
# Author: Engineering Team <engineering@example.com>
cmake_minimum_required(VERSION 3.27)
project(software_concepts_reference
        VERSION 1.0.0
        DESCRIPTION "Material de referencia de conceitos de engenharia de software."
        HOMEPAGE_URL "https://git.example.com/software-concepts-reference"
        LANGUAGES C)

set(CMAKE_C_STANDARD 17)
include_directories(include)

file(GLOB SOURCES src/*.c)
add_executable(app ${SOURCES})

enable_testing()
add_test(NAME unit COMMAND app)
