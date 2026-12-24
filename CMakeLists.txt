cmake_minimum_required(VERSION 3.20)
project(cpp_algorithms LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE Release)
endif()

option(SANITIZE "Build with the address and undefined-behavior sanitizers" OFF)

enable_testing()

# Each program is one file with its own main(). For each one, CTest checks two
# things: it exits with 0, and its printed result contains the expected line.
function(add_program name source expected)
  add_executable(${name} ${source})
  target_compile_options(${name} PRIVATE -Wall -Wextra -Wpedantic)
  if(SANITIZE)
    target_compile_options(${name} PRIVATE -g -fno-omit-frame-pointer
      -fsanitize=address,undefined -fno-sanitize-recover=undefined)
    target_link_options(${name} PRIVATE -fsanitize=address,undefined)
  endif()
  add_test(NAME ${name}_runs COMMAND ${name})
  set_tests_properties(${name}_runs PROPERTIES TIMEOUT 10)
  if(NOT expected STREQUAL "")
    add_test(NAME ${name}_output COMMAND ${name})
    set_tests_properties(${name}_output PROPERTIES
      TIMEOUT 10 PASS_REGULAR_EXPRESSION "${expected}")
  endif()
endfunction()

add_program(radix_sort radix-sort-and-disjoint-sets/radix_sort.cpp
  "sorted: 2, 24, 45, 66, 75, 90, 170, 802.*check: OK")
add_program(disjoint_sets radix-sort-and-disjoint-sets/disjoint_sets.cpp
  "same_set.0, 3.\\?  yes.*same_set.0, 4.\\?  no.*same_set.4, 6.\\?  no")
add_program(topological_sort topological-sort/topological_sort.cpp
  "Engr104.*CE122.*CE222.*CE223.*CE224.*CE496\nCE497")
add_program(maze maze-generator-union-find/maze.cpp
  "walls knocked down: 24 ")
add_program(kruskal_mst kruskal-mst/kruskal_mst.cpp
  "Kruskal's:.*Total weight: 40.*Prim's:.*Total weight: 40")
add_program(optimal_bst optimal-bst/optimal_bst.cpp
  "Optimal BST cost: 2\\.7\n")
# The code table depends on the standard library's hash order, so only the exit code is checked.
add_program(huffman huffman-coding/huffman.cpp "")
