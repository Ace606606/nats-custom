cmake_minimum_required(VERSION 3.18)
project(cpp_nats_produser)

add_compile_options(-Wall -Wextra -Werror)

add_subdirectory(lib)

add_executable(producer src/producer.cpp)

target_link_libraries(producer PRIVATE nats::c)