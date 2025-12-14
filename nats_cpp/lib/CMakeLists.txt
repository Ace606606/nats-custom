cmake_minimum_required(VERSION 3.28)

project(nats_c_wrapper LANGUAGES C)

option(NATS_ENABLE_TLS "Enable TLS support" OFF)
option(NATS_ENABLE_STREAMING "Enable Streaming" OFF)
option(NATS_ENABLE_SODIUM "Enable libsodium support" OFF)

set(NATS_PLATFORM_DIR unix)
set(NATS_OS_DEF LINUX)

find_package(Threads REQUIRED)

if(NATS_ENABLE_TLS)
    find_package(OpenSSL REQUIRED)
endif()

if(NATS_ENABLE_SODIUM)
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(SODIUM REQUIRED libsodium)
endif()

set(NATS_SRC_DIR ${CMAKE_CURRENT_SOURCE_DIR}/nats.c/src)

file(GLOB NATS_CORE_SOURCES
    ${NATS_SRC_DIR}/*.c
    ${NATS_SRC_DIR}/glib/*.c
    ${NATS_SRC_DIR}/${NATS_PLATFORM_DIR}/*.c
)

if(NATS_ENABLE_STREAMING)
    file(GLOB NATS_STREAMING_SOURCES
        ${NATS_SRC_DIR}/stan/*.c    
    )
endif()

add_library(nats_c_static STATIC
    ${NATS_CORE_SOURCES}
    ${NATS_STREAMING_SOURCES}
)

add_library(nats::c ALIAS nats_c_static)

target_include_directories(nats_c_static
    PUBLIC
        ${NATS_SRC_DIR}
        ${NATS_SRC_DIR}/include
        ${NATS_SRC_DIR}/${NATS_PLATFORM_DIR}
)

if(NATS_ENABLE_TLS)
    target_include_directories(nats_c_static PUBLIC ${OPENSSL_INCLUDE_DIR})
endif()

if(NATS_ENABLE_SODIUM)
    target_include_directories(nats_c_static PUBLIC ${SODIUM_INCLUDE_DIR})
endif()

target_compile_definitions(nats_c_static
    PRIVATE
        NATS_STATIC
        ${NATS_OS_DEF}
        _REENTRANT
)

if(NATS_ENABLE_TLS)
    target_compile_definitions(nats_c_static PRIVATE NATS_HAS_TLS)
endif()

if(NATS_ENABLE_STREAMING)
    target_compile_definitions(nats_c_static PRIVATE NATS_HAS_STREAMING)
endif()

if(NATS_ENABLE_SODIUM)
    target_compile_definitions(nats_c_static PRIVATE NATS_USE_LIBSODIUM)
endif()

# nats.c использует статические функции и параметры, которые не всегда используются 
target_compile_options(nats_c_static PRIVATE
    -Wno-unused-parameter
    -Wno-unused-function
)

target_link_libraries(nats_c_static
    PUBLIC
        Threads::Threads
)

if(NATS_ENABLE_TLS)
    target_link_libraries(nats_c_static PUBLIC OpenSSL::SSL OpenSSL::Crypto)
endif()

if(NATS_ENABLE_SODIUM)
    target_link_libraries(nats_c_static PUBLIC ${SODIUM_LIBRARIES})
endif()