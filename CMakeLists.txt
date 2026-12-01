cmake_minimum_required(VERSION 3.28)
project(nanommo VERSION 0.97.9 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
# With Clang, CMake looks for C++20 modules, which we don't use.
set(CMAKE_CXX_SCAN_FOR_MODULES OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

# MSVC reads the sources as UTF-8 only when told, and protobuf's generated
# code has more sections than an object file holds by default.
if(MSVC)
  add_compile_options(/utf-8 /bigobj)
else()
  add_compile_options(-fno-omit-frame-pointer)
endif()

# address,undefined, or thread, which can't go with address.
set(NANOMMO_SANITIZE "" CACHE STRING "Sanitizers to build with")
if(NANOMMO_SANITIZE)
  add_compile_options(-fsanitize=${NANOMMO_SANITIZE} -fno-sanitize-recover=all)
  add_link_options(-fsanitize=${NANOMMO_SANITIZE})
endif()

include(FetchContent)
# raylib and prometheus-cpp take patches of ours, from tools/patches, and the
# build makes the tests' certificates with scripts/certificates.sh. Windows has
# no patch or sh, so there they're Git for Windows', from beside the git we
# find, and never another on the PATH: GitHub's runners have Strawberry Perl's
# patch 2.5.9, which can't apply ours. Git's sh, from its bin, puts Git's tools
# on the PATH for the script.
if(WIN32)
  find_package(Git REQUIRED)
  # git is in Git's cmd or bin, or in its mingw64/bin.
  get_filename_component(git_dir "${GIT_EXECUTABLE}" DIRECTORY)
  find_program(NANOMMO_PATCH patch
    HINTS "${git_dir}/../usr/bin" "${git_dir}/../../usr/bin"
    NO_DEFAULT_PATH REQUIRED)
  find_program(NANOMMO_SH sh HINTS "${git_dir}/../bin" "${git_dir}/../../bin"
    NO_DEFAULT_PATH REQUIRED)
else()
  set(NANOMMO_PATCH patch)
  set(NANOMMO_SH sh)
endif()
set(ABSL_PROPAGATE_CXX_STD ON)
FetchContent_Declare(
  abseil
  URL https://github.com/abseil/abseil-cpp/archive/refs/tags/20260817.0.tar.gz
  URL_HASH SHA256=f7e05179df39c45434cad433f5783840bb3788ef322976f9138bc6b72b3a107d
  SYSTEM
  EXCLUDE_FROM_ALL
)
FetchContent_MakeAvailable(abseil)

FetchContent_Declare(
  googletest
  URL https://github.com/google/googletest/archive/refs/tags/v1.18.0.tar.gz
  URL_HASH SHA256=6e3191c1455468b3fc35a417fb565c1c5071aee1b7e7f85e30cf48a98d37d8b5
)
FetchContent_MakeAvailable(googletest)
enable_testing()

FetchContent_Declare(
  raylib
  URL https://github.com/raysan5/raylib/archive/refs/tags/6.2.tar.gz
  URL_HASH SHA256=df7a13129b1bec9e73a6962efff170beba310ee6eab8f94cd000b7316b4db5ee
  # On OpenGL ES, raylib 6.2 transposes one matrix on the CPU, as the first
  # WebGL couldn't, but hands WebGL an array of them, the bones', untransposed;
  # the patch transposes those on the CPU too. Without it, people in a browser
  # grow spindles.
  PATCH_COMMAND ${NANOMMO_PATCH} -p1 -i ${PROJECT_SOURCE_DIR}/tools/patches/raylib-webgl-bone-matrices.patch
  SYSTEM
)
FetchContent_Declare(
  imgui
  URL https://github.com/ocornut/imgui/archive/refs/tags/v1.93.0.tar.gz
  URL_HASH SHA256=f7bf6bc76e5d79d40d751096663e6c5d18daf08129dd52e7f7b09e4251c8eeee
)
FetchContent_Declare(
  rlimgui
  URL https://github.com/raylib-extras/rlImGui/archive/5c17e70e98ae9f50ca94bdcad0e3b3536b46a203.tar.gz
  URL_HASH SHA256=008e1f8012549c561ae00fce52a5b2c81e3d52604f270cd8ade9ee6d299a166d
)
# In a browser, raylib draws with WebGL 2, which is OpenGL ES 3.0.
if(EMSCRIPTEN)
  set(PLATFORM Web CACHE STRING "raylib's platform" FORCE)
  set(OPENGL_VERSION "ES 3.0" CACHE STRING "raylib's OpenGL" FORCE)
endif()
FetchContent_MakeAvailable(raylib imgui rlimgui)
# By default, raylib skins on the CPU. This leaves it to our vertex shader.
target_compile_definitions(raylib PRIVATE SUPPORT_GPU_SKINNING=1)
# WebGL 2 reads a texture back as RGBA bytes and no other way, as when the
# trees' colours are read from theirs, so raylib reads them so.
if(EMSCRIPTEN)
  target_compile_definitions(raylib PRIVATE FBO_READ_TEXTURE_AS_RGBA)
endif()

set(protobuf_INSTALL OFF)
# Built with Emscripten, protoc would be WebAssembly, which can't run here.
if(EMSCRIPTEN)
  set(protobuf_BUILD_PROTOC_BINARIES OFF)
  set(protobuf_BUILD_LIBUPB OFF)
  set(protobuf_BUILD_TESTS OFF)
endif()
set(protobuf_WITH_ZLIB OFF)
# With MSVC, protobuf links the C runtime statically unless told, and the rest
# of us link it as a DLL.
set(protobuf_MSVC_STATIC_RUNTIME OFF)
FetchContent_Declare(
  protobuf
  URL https://github.com/protocolbuffers/protobuf/archive/refs/tags/v36.2.tar.gz
  URL_HASH SHA256=7e7eaf580ec77f1a392ff1ab1013c13d3b04a6716f002f697f67f3c1113f0530
  SYSTEM
)
FetchContent_MakeAvailable(protobuf)
include(${protobuf_SOURCE_DIR}/cmake/protobuf-generate.cmake)
# So the web build runs a protoc built for this machine, of the same version:
# the release preset's.
if(EMSCRIPTEN)
  set(NANOMMO_HOST_PROTOC "" CACHE FILEPATH "protoc, built for this machine")
  if(NOT EXISTS "${NANOMMO_HOST_PROTOC}")
    message(FATAL_ERROR "The web build runs protoc from NANOMMO_HOST_PROTOC, "
      "\"${NANOMMO_HOST_PROTOC}\": build the release preset first")
  endif()
  add_executable(protobuf::protoc IMPORTED)
  set_target_properties(protobuf::protoc PROPERTIES
    IMPORTED_LOCATION ${NANOMMO_HOST_PROTOC})
endif()

FetchContent_Declare(
  asio
  URL https://github.com/chriskohlhoff/asio/archive/refs/tags/asio-1-39-0.tar.gz
  URL_HASH SHA256=cc27087fad4b6d85c6b8e4c896c57144b417cfc5a5eab9e204565f51adaec1de
)
FetchContent_MakeAvailable(asio)
add_library(asio INTERFACE)
# asio/include is a symbolic link to include, which Windows makes only in
# developer mode, so we name the folder itself.
target_include_directories(asio SYSTEM INTERFACE ${asio_SOURCE_DIR}/include)
# asio brings in windows.h, which would otherwise define min and max, and names
# raylib has, such as Rectangle and CloseWindow.
if(WIN32)
  target_compile_definitions(asio INTERFACE
    NOMINMAX WIN32_LEAN_AND_MEAN NOGDI NOUSER _WIN32_WINNT=0x0A00)
endif()

# Tracy's macros compile to nothing without -DTRACY_ENABLE=ON. On demand,
# it records nothing until a profiler connects.
set(TRACY_ON_DEMAND ON)
FetchContent_Declare(
  tracy
  URL https://github.com/wolfpld/tracy/archive/refs/tags/v0.15.0.tar.gz
  URL_HASH SHA256=3d57da54aa67d7875da1e8fecd0bd5957675cef73c27dd52bffb6ab8d290a5e6
  SYSTEM
)
FetchContent_MakeAvailable(tracy)

# The rest are the servers' and the tools', which a browser doesn't run.
if(NOT EMSCRIPTEN)

set(ENABLE_PUSH OFF)
set(ENABLE_COMPRESSION OFF)
set(ENABLE_TESTING OFF)
FetchContent_Declare(
  prometheus-cpp
  URL https://github.com/jupp0r/prometheus-cpp/releases/download/v1.3.0/prometheus-cpp-with-submodules.tar.gz
  URL_HASH SHA256=62bc2cc9772db2314dbaae506ae2a75c8ee897dab053d8729e86a637b018fdb6
  PATCH_COMMAND ${NANOMMO_PATCH} -p1 -i ${PROJECT_SOURCE_DIR}/tools/patches/civetweb-stop-flag.patch
  SYSTEM
)
FetchContent_MakeAvailable(prometheus-cpp)
# civetweb serves the metrics, and stops its threads with a plain int unless
# we ask for atomics.
target_compile_definitions(civetweb PRIVATE STOP_FLAG_NEEDS_LOCK)

set(BUILD_SHARED_LIBS OFF)
set(DISABLE_TESTS ON)
FetchContent_Declare(
  hiredis
  URL https://github.com/redis/hiredis/archive/refs/tags/v1.5.1.tar.gz
  URL_HASH SHA256=f5ec19151c0f4f15ca018c22b17b6f6739a672a4fc0c085b692aef69a154ebef
  SYSTEM
)
FetchContent_MakeAvailable(hiredis)

FetchContent_Declare(
  json
  URL https://github.com/nlohmann/json/releases/download/v3.12.0/json.tar.xz
  URL_HASH SHA256=42f6e95cad6ec532fd372391373363b62a14af6d771056dbfc86160e6dfff7aa
  SYSTEM
)
FetchContent_MakeAvailable(json)

# Consul speaks plain HTTP inside Docker's network, so httplib needs no TLS or
# compression.
set(HTTPLIB_USE_OPENSSL_IF_AVAILABLE OFF)
set(HTTPLIB_USE_ZLIB_IF_AVAILABLE OFF)
set(HTTPLIB_USE_BROTLI_IF_AVAILABLE OFF)
set(HTTPLIB_USE_ZSTD_IF_AVAILABLE OFF)
set(HTTPLIB_NO_EXCEPTIONS ON)
set(HTTPLIB_INSTALL OFF)
# glibc looks names up for httplib on a thread ThreadSanitizer can't see.
if(NANOMMO_SANITIZE MATCHES "thread")
  set(HTTPLIB_USE_NON_BLOCKING_GETADDRINFO OFF)
endif()
FetchContent_Declare(
  httplib
  URL https://github.com/yhirose/cpp-httplib/archive/refs/tags/v0.67.0.tar.gz
  URL_HASH SHA256=be711ddaf7a3655d8f23aa5655709250b24d247aedd4b2629989d18b6164e5be
  SYSTEM
)
FetchContent_MakeAvailable(httplib)

# smollerGraph, the graph database from its own series, as a library, for
# checking the content as a graph (content/graph.h). It names Abseil, and its
# sg names httplib, as we do, so, declared after both, it builds with ours,
# httplib's lookups set for ThreadSanitizer; its tests, and the GoogleTest
# they use, stay out when another project fetches it.
FetchContent_Declare(
  smollergraph
  URL https://github.com/nenuadrian/smollerGraph/archive/refs/tags/v0.20.2.tar.gz
  URL_HASH SHA256=224f3c41da983a5849c177188e5bed450704f6d34a4143b4e3acd50b000ebeb5
  SYSTEM
  EXCLUDE_FROM_ALL
)
FetchContent_MakeAvailable(smollergraph)
# smollerGraph asks for GCC's and Clang's warnings, which cl takes for others.
if(MSVC)
  get_target_property(options smollergraph COMPILE_OPTIONS)
  list(REMOVE_ITEM options -Wall -Wextra -Wpedantic)
  set_target_properties(smollergraph PROPERTIES COMPILE_OPTIONS "${options}")
endif()

# The MySQL client and libsodium, as targets of ours. On Windows, they're
# vcpkg's, which come with CMake's configs, and there's no pkg-config.
add_library(nanommo_mysqlclient INTERFACE)
add_library(nanommo_sodium INTERFACE)
if(WIN32)
  find_package(unofficial-libmysql CONFIG REQUIRED)
  find_package(unofficial-sodium CONFIG REQUIRED)
  # The MySQL client's headers are in include/mysql, which its target leaves
  # out.
  get_target_property(include unofficial::libmysql::libmysql
    INTERFACE_INCLUDE_DIRECTORIES)
  find_path(mysql_include mysql.h HINTS ${include} PATH_SUFFIXES mysql
    NO_DEFAULT_PATH REQUIRED)
  target_include_directories(nanommo_mysqlclient SYSTEM INTERFACE
    ${mysql_include})
  target_link_libraries(nanommo_mysqlclient INTERFACE
    unofficial::libmysql::libmysql)
  target_link_libraries(nanommo_sodium INTERFACE unofficial-sodium::sodium)
else()
  find_package(PkgConfig REQUIRED)
  # Homebrew keeps mysql-client and OpenSSL out of the places pkg-config and
  # CMake look in.
  if(APPLE)
    foreach(package mysql-client openssl@3)
      execute_process(
        COMMAND brew --prefix ${package}
        OUTPUT_VARIABLE prefix
        OUTPUT_STRIP_TRAILING_WHITESPACE
        ERROR_QUIET
      )
      list(APPEND CMAKE_PREFIX_PATH ${prefix})
    endforeach()
  endif()
  pkg_check_modules(mysqlclient REQUIRED IMPORTED_TARGET mysqlclient)
  pkg_check_modules(sodium REQUIRED IMPORTED_TARGET libsodium)
  target_link_libraries(nanommo_mysqlclient INTERFACE PkgConfig::mysqlclient)
  target_link_libraries(nanommo_sodium INTERFACE PkgConfig::sodium)
endif()
find_package(OpenSSL 3 REQUIRED)
endif()

add_library(imgui
  ${imgui_SOURCE_DIR}/imgui.cpp
  ${imgui_SOURCE_DIR}/imgui_demo.cpp
  ${imgui_SOURCE_DIR}/imgui_draw.cpp
  ${imgui_SOURCE_DIR}/imgui_tables.cpp
  ${imgui_SOURCE_DIR}/imgui_widgets.cpp
  ${rlimgui_SOURCE_DIR}/rlImGui.cpp
)
target_include_directories(imgui PUBLIC ${imgui_SOURCE_DIR} ${rlimgui_SOURCE_DIR})
target_link_libraries(imgui PUBLIC raylib)
target_compile_options(imgui PRIVATE -w)

if(MSVC)
  add_compile_options(/W3)
  add_compile_definitions(_CRT_SECURE_NO_WARNINGS)
else()
  add_compile_options(-Wall -Wextra -Wpedantic)
  # A designated initializer leaves the fields it doesn't name at their
  # defaults, which is how we use it, so a warning for each of them buries the
  # ones that matter.
  add_compile_options(-Wno-missing-field-initializers)
endif()

option(NANOMMO_COVERAGE "Count the lines the tests run, with Clang" OFF)
if(NANOMMO_COVERAGE)
  add_compile_options(-fprofile-instr-generate -fcoverage-mapping)
  add_link_options(-fprofile-instr-generate)
endif()

option(NANOMMO_FUZZ "Build the fuzzers in tools/fuzz/, with Clang" OFF)
if(NANOMMO_FUZZ)
  # So that libFuzzer sees which of our code each input reaches.
  add_compile_options(-fsanitize=fuzzer-no-link)
endif()

add_subdirectory(protocol)
add_subdirectory(content)
add_subdirectory(terrain)
add_subdirectory(server)
add_subdirectory(client)
if(NOT EMSCRIPTEN)
  add_subdirectory(gateway)
  add_subdirectory(bot)
  add_subdirectory(tools/cheat)
  add_subdirectory(tools/cinema)
endif()
if(NANOMMO_FUZZ)
  add_subdirectory(tools/fuzz)
endif()

find_package(Doxygen)
if(DOXYGEN_FOUND AND NOT EMSCRIPTEN)
  FetchContent_Declare(
    doxygen_awesome
    URL https://github.com/jothepro/doxygen-awesome-css/archive/refs/tags/v2.5.0.tar.gz
    URL_HASH SHA256=959b6e9369a0f5c7c0a9beba34b18a02bc5e788e68f6733975908f133a784dd5
  )
  FetchContent_MakeAvailable(doxygen_awesome)

  set(DOXYGEN_PROJECT_NAME "nanoMMO")
  set(DOXYGEN_PROJECT_BRIEF "Building an MMO: The Engineering Series")
  set(DOXYGEN_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/docs)
  # The README is named by its whole path, as Doxygen 1.9 takes any file named
  # README.md to be the main page, docs/decisions' too.
  set(DOXYGEN_USE_MDFILE_AS_MAINPAGE ${CMAKE_SOURCE_DIR}/README.md)
  # A folder's README.md would be its page under Files, and docs/decisions'
  # and docs/postmortems' are pages of their own.
  set(DOXYGEN_IMPLICIT_DIR_DOCS NO)
  # The README's screens, which Doxygen copies into the API docs, and its
  # picture of the game, which docs/doxygen/filter.sh points at beside the pages.
  set(DOXYGEN_IMAGE_PATH ${CMAKE_SOURCE_DIR}/docs/screens)
  set(DOXYGEN_HTML_EXTRA_FILES ${CMAKE_SOURCE_DIR}/.github/game.gif)
  set(DOXYGEN_EXTRACT_ALL YES)
  set(DOXYGEN_EXCLUDE_PATTERNS *_test.cc)
  # The templates are for writing a record or a postmortem, so they aren't
  # pages.
  set(DOXYGEN_EXCLUDE
    ${CMAKE_SOURCE_DIR}/docs/decisions/template.md
    ${CMAKE_SOURCE_DIR}/docs/postmortems/template.md
  )
  # Each class, function and file links to its code, highlighted, at the line
  # that defines it, and the code shows as it's written, comments and all.
  set(DOXYGEN_SOURCE_BROWSER YES)
  set(DOXYGEN_STRIP_CODE_COMMENTS NO)
  # The menu, with a link to the code on GitHub after the pages.
  set(DOXYGEN_LAYOUT_FILE ${CMAKE_SOURCE_DIR}/docs/doxygen/layout.xml)
  set(DOXYGEN_GENERATE_TREEVIEW YES)
  set(DOXYGEN_DISABLE_INDEX NO)
  set(DOXYGEN_FULL_SIDEBAR NO)
  set(DOXYGEN_HTML_COLORSTYLE LIGHT)
  set(DOXYGEN_HTML_EXTRA_STYLESHEET
    ${doxygen_awesome_SOURCE_DIR}/doxygen-awesome.css
    ${doxygen_awesome_SOURCE_DIR}/doxygen-awesome-sidebar-only.css
  )
  # The Markdown files go through docs/doxygen/filter.sh, which files the
  # decision records under the groups of their index, and the postmortems
  # under theirs, for the menu, and points links to sections at their pages.
  set(DOXYGEN_FILTER_PATTERNS
    "*.md=sh ${CMAKE_SOURCE_DIR}/docs/doxygen/filter.sh https://github.com/nenuadrian/nanoMMO"
  )
  # Each page in docs/ is a page of its own in the menu, after the README, in
  # the order the README lists them, and the island and the client in a
  # browser under the pages the README lists them under (filter.sh).
  doxygen_add_docs(docs
    README.md docs/getting-started.md
    docs/gameplay.md docs/content.md docs/npcs.md docs/graphics.md docs/cinema.md
    docs/worlds.md docs/island.md docs/networking.md docs/accounts.md
    docs/saving.md docs/website.md docs/monitoring.md docs/benchmarking.md
    docs/reliability.md docs/postmortems/README.md docs/postmortems
    docs/deployment.md docs/web.md docs/translations.md docs/checks.md docs/releases.md
    docs/decisions/README.md docs/decisions
    protocol content terrain server gateway bot client tools/cheat tools/cinema)
endif()
