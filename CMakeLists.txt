#
# Copyright (c) 2016-2017 Vinnie Falco (vinnie dot falco at gmail dot com)
# Copyright (c) 2024 Mohammad Nejati
#
# Distributed under the Boost Software License, Version 1.0. (See accompanying
# file LICENSE_1_0.txt or copy at http://www.boost.org/LICENSE_1_0.txt)
#
# Official repository: https://github.com/boostorg/beast
#

project(http-client-awaitable LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(http-client-awaitable
  src/http_client_awaitable.cpp)

add_executable(https-client-awaitable
  src/https_client_awaitable.cpp)

find_package(Boost REQUIRED CONFIG COMPONENTS headers)

find_package(OpenSSL REQUIRED)

target_link_libraries(http-client-awaitable PRIVATE Boost::headers)

target_link_libraries(https-client-awaitable PRIVATE Boost::headers OpenSSL::SSL OpenSSL::Crypto)

