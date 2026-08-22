cmake_minimum_required(VERSION 3.20)

project(Musica VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMKAE_CXX_STANDARD_REQUIRED ON)

add_library(common
    src/common/message.cc
)

target_include_directories(common
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

# Musica server

add_executable(musica_server
    src/musica_server/main.cc
)

target_link_libraries(musica_server
    PRIVATE
        common
)

# Musica client 

add_executable(musica_client
    src/musica_client/main.cc
)

target_link_libraries(musica_client
    PRIVATE
        common
)