cmake_minimum_required(VERSION 3.24)
project(chabert LANGUAGES CXX)

# ---- Podesavanja ----
option(CHABERT_ASAN "Address i UB sanitizer" ON)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_compile_options(-Wall -Wextra -Wpedantic)
if(CHABERT_ASAN)
    add_compile_options(-fsanitize=address,undefined)
    add_link_options(-fsanitize=address,undefined)
endif()

# ---- Biblioteka ----
add_library(chabert
        src/memtable.cpp
)
target_include_directories(chabert PUBLIC src)

# ---- Testovi ----
include(FetchContent)
FetchContent_Declare(googletest
        URL https://github.com/google/googletest/archive/refs/tags/v1.17.0.tar.gz
)
FetchContent_MakeAvailable(googletest)

enable_testing()
include(GoogleTest)

add_executable(chabert_tests
        tests/memtable_test.cpp
)
target_link_libraries(chabert_tests PRIVATE chabert GTest::gtest_main)
gtest_discover_tests(chabert_tests)