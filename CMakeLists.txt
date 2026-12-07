cmake_minimum_required(VERSION 3.22)
project(shun4mishu VERSION 1.0 DESCRIPTION "A Discord bot with Chinese")

add_subdirectory(DPP)

add_executable(${PROJECT_NAME}
    src/main.cpp
    src/env_parser/env_parser.cpp
    src/converter/converter.cpp
    src/typist/typist.cpp
)

target_link_libraries(${PROJECT_NAME} PRIVATE dpp)

set_target_properties(${PROJECT_NAME} PROPERTIES
    CXX_STANDARD 17
    CXX_STANDARD_REQUIRED ON
)
