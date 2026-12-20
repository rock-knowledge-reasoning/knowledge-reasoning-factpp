# CMakeLists.txt has to be located in the project folder and cmake has to be
# executed from 'project/build' with 'cmake ../'.
cmake_minimum_required(VERSION 3.10)
find_package(Rock)
project(factpp
        VERSION 1.6.4
        DESCRIPTION "FaCT++ an OWL-DL Reasoner"
)

rock_doxygen()

add_custom_target(factpp ALL COMMAND ${CMAKE_MAKE_PROGRAM} -C
${CMAKE_CURRENT_SOURCE_DIR})
add_custom_target(cleanup COMMAND ${CMAKE_MAKE_PROGRAM} -C
${CMAKE_CURRENT_SOURCE_DIR} clean)

set(TARGET_NAME ${PROJECT_NAME})
set(LIBRARY_NAME "fact")
rock_prepare_pkgconfig(${TARGET_NAME} ON)

install(DIRECTORY Kernel/ FaCT++.C/
    DESTINATION include/${PROJECT_NAME}
    FILES_MATCHING PATTERN "*.h"
    PATTERN "obj" EXCLUDE
)

install(FILES Kernel/obj/libKernel.a
    FaCT++.C/obj/libfact.so
    DESTINATION lib/
)
