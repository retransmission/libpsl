# Note: this isn't a full CMakeLists.txt for this project.
# This is just the minimum subset needed for building an embedded
# static library into Transmission.

cmake_minimum_required(VERSION 3.13)

set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/version.txt")
file(STRINGS "${CMAKE_CURRENT_SOURCE_DIR}/version.txt" LIBPSL_VERSION LIMIT_COUNT 1)

project(psl
  VERSION ${LIBPSL_VERSION}
  LANGUAGES C
)
set(LIBPSL_VERSION_MAJOR ${psl_VERSION_MAJOR})
set(LIBPSL_VERSION_MINOR ${psl_VERSION_MINOR})
set(LIBPSL_VERSION_PATCH ${psl_VERSION_PATCH})
math(EXPR LIBPSL_VERSION_NUMBER
  "(${LIBPSL_VERSION_MAJOR} << 16) | (${LIBPSL_VERSION_MINOR} << 8) | ${LIBPSL_VERSION_PATCH}"
  OUTPUT_FORMAT HEXADECIMAL
)

set(PSL_FILE "${CMAKE_CURRENT_SOURCE_DIR}/list/public_suffix_list.dat")
set(SUFFIXES_DAFSA_H "${CMAKE_CURRENT_BINARY_DIR}/suffixes_dafsa.h")
set(LIBPSL_H "${CMAKE_CURRENT_BINARY_DIR}/include/libpsl.h")

find_program(
  PYTHON python
  NAMES python2 python3 python3.7
  HINTS /usr/pkg/bin
  REQUIRED
)
add_custom_command(
  OUTPUT "${SUFFIXES_DAFSA_H}"
  COMMAND "${PYTHON}"
  "${CMAKE_CURRENT_SOURCE_DIR}/src/psl-make-dafsa"
  --output-format=cxx+
  "${PSL_FILE}"
  "${SUFFIXES_DAFSA_H}"
  DEPENDS "${PSL_FILE}" "${CMAKE_CURRENT_SOURCE_DIR}/src/psl-make-dafsa"
  VERBATIM
)

configure_file(
  "${CMAKE_CURRENT_SOURCE_DIR}/include/libpsl.h.in"
  "${LIBPSL_H}"
)

add_library(${PROJECT_NAME} STATIC
  src/lookup_string_in_fixed_set.c
  src/psl.c
  "${SUFFIXES_DAFSA_H}"
)

target_compile_definitions(${PROJECT_NAME}
  PRIVATE
    "PACKAGE_VERSION=\"${LIBPSL_VERSION}\""
    BUILDING_PSL=1
    PSL_STATIC=1

    # ensure that builtin list is enabled even though the client code
    # is going to ensure utf8 + lowercase instead of bundling more
    # dependencies here (e.g. libidn2, libunistring)
    ENABLE_BUILTIN=1
)

target_include_directories(${PROJECT_NAME}
  PUBLIC
    "${CMAKE_CURRENT_BINARY_DIR}/include"
  PRIVATE
    "${CMAKE_CURRENT_BINARY_DIR}"
)
add_library(psl::psl ALIAS ${PROJECT_NAME})

if(PROJECT_SOURCE_DIR STREQUAL CMAKE_SOURCE_DIR)
  install(TARGETS ${PROJECT_NAME} DESTINATION lib)
  install(FILES "${LIBPSL_H}" DESTINATION include)
endif()
