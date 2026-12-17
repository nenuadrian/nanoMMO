cmake_minimum_required(VERSION 3.28)
project(nanommo VERSION 0.118.39 LANGUAGES CXX)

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
  # Compilers for Arm, and for x86 with -march, fuse a multiply and an add into
  # one instruction, which rounds once where two would round twice. A place
  # worked out on the server and in the client's prediction would come out a
  # millimetre apart now and then, and the terrain's heights would differ.
  # MSVC leaves them apart unless asked with /fp:contract.
  add_compile_options(-fno-omit-frame-pointer -ffp-contract=off)
endif()

# A browser and a phone run the client alone, which leaves out the servers, the
# bots and the tools with their libraries, and the tests.
if(EMSCRIPTEN OR ANDROID)
  set(NANOMMO_CLIENT_ONLY ON)
endif()

# Android builds and release clients are handed out, which makes the compiler
# write paths in traces and debug info from the repository top, as
# client/sound/audio.cc, with build and ndk for those folders.
option(NANOMMO_PACKAGE "Build the client for a release's download" OFF)
if(ANDROID OR NANOMMO_PACKAGE)
  add_compile_options(
    -ffile-prefix-map=${CMAKE_SOURCE_DIR}/=
    -ffile-prefix-map=${CMAKE_BINARY_DIR}/=build/
  )
endif()
if(ANDROID)
  add_compile_options(-ffile-prefix-map=${ANDROID_NDK}/=ndk/)
endif()

# address,undefined, or thread, which can't go with address.
set(NANOMMO_SANITIZE "" CACHE STRING "Sanitizers to build with")
if(NANOMMO_SANITIZE)
  add_compile_options(-fsanitize=${NANOMMO_SANITIZE} -fno-sanitize-recover=all)
  add_link_options(-fsanitize=${NANOMMO_SANITIZE})
endif()

include(FetchContent)
# raylib, rlImGui, MuJoCo and prometheus-cpp take patches from tools/patches,
# which its README lists with what each fixes, and
# scripts/certificates.sh makes the test certificates. Windows uses the patch
# and sh of Git for Windows, beside the git found, as runners' Strawberry Perl
# patch 2.5.9 fails on ours, and its sh puts Git's tools on the PATH.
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

set(protobuf_INSTALL OFF)
# Built for a browser or a phone, protoc couldn't run on this machine.
if(NANOMMO_CLIENT_ONLY)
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
  URL https://github.com/protocolbuffers/protobuf/archive/refs/tags/v37.0.tar.gz
  URL_HASH SHA256=4183b5142e70e8be782db7dcb63b97b6ae2e7583800d850c50d11d40ddf0f58f
  SYSTEM
)
FetchContent_MakeAvailable(protobuf)
include(${protobuf_SOURCE_DIR}/cmake/protobuf-generate.cmake)
# The protoc preset builds protobuf's compiler for this machine and stops here,
# before the libraries a computer build needs. Web and Android builds run that
# protoc, matching their protobuf version.
option(NANOMMO_PROTOC_ONLY "Build protoc alone, for this machine" OFF)
if(NANOMMO_PROTOC_ONLY)
  return()
endif()
if(NANOMMO_CLIENT_ONLY)
  set(NANOMMO_HOST_PROTOC "" CACHE FILEPATH "protoc, built for this machine")
  if(NOT EXISTS "${NANOMMO_HOST_PROTOC}")
    message(FATAL_ERROR "This build runs protoc from NANOMMO_HOST_PROTOC, "
      "\"${NANOMMO_HOST_PROTOC}\", so build the protoc preset first")
  endif()
  add_executable(protobuf::protoc IMPORTED)
  set_target_properties(protobuf::protoc PROPERTIES
    IMPORTED_LOCATION ${NANOMMO_HOST_PROTOC})
endif()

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
  # On OpenGL ES raylib 6.2 transposes one matrix on the CPU, as WebGL 1
  # couldn't, but hands WebGL the bone matrix array untransposed, which the
  # patch fixes. Without it, people in a browser grow spindles.
  PATCH_COMMAND ${NANOMMO_PATCH} -p1 -i ${PROJECT_SOURCE_DIR}/tools/patches/raylib-webgl-bone-matrices.patch
  SYSTEM
)
FetchContent_Declare(
  imgui
  URL https://github.com/ocornut/imgui/archive/refs/tags/v1.93.1.tar.gz
  URL_HASH SHA256=ab054563b427b32d3096a1bd975813d355aaabecfeb537f13cfda9d1dedfe2af
)
FetchContent_Declare(
  rlimgui
  URL https://github.com/raylib-extras/rlImGui/archive/5c17e70e98ae9f50ca94bdcad0e3b3536b46a203.tar.gz
  URL_HASH SHA256=008e1f8012549c561ae00fce52a5b2c81e3d52604f270cd8ade9ee6d299a166d
  # raylib's Android window counts as full screen, which rlImGui sizes by a
  # monitor reported as 0 by 0, warning twice a frame, and the patch uses the
  # screen size. Pixel sizes keep the icon font unscaled, as in a browser.
  PATCH_COMMAND ${NANOMMO_PATCH} -p1 -i ${PROJECT_SOURCE_DIR}/tools/patches/rlimgui-android-display.patch
)
# In a browser, raylib draws with WebGL 2, which is OpenGL ES 3.0, and a
# phone has OpenGL ES 3.0 of its own, where raylib would pick ES 2.0.
if(EMSCRIPTEN)
  set(PLATFORM Web CACHE STRING "raylib's platform" FORCE)
  set(OPENGL_VERSION "ES 3.0" CACHE STRING "raylib's OpenGL" FORCE)
elseif(ANDROID)
  set(PLATFORM Android CACHE STRING "raylib's platform" FORCE)
  set(OPENGL_VERSION "ES 3.0" CACHE STRING "raylib's OpenGL" FORCE)
endif()
FetchContent_MakeAvailable(raylib imgui rlimgui)
# By default, raylib skins on the CPU. This leaves it to our vertex shader.
target_compile_definitions(raylib PRIVATE SUPPORT_GPU_SKINNING=1)
# OpenGL ES reads a texture back as RGBA bytes, which is the one way it
# promises, and raylib reads a picture drawn off screen back that way
# (client/render/offscreen.cc).
if(EMSCRIPTEN OR ANDROID)
  target_compile_definitions(raylib PRIVATE FBO_READ_TEXTURE_AS_RGBA)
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

# EnTT, whose entities Campus Martius's field is made of (server/world/field.h). It's
# headers alone, and the world's rules take it, so the browser's build does
# too.
FetchContent_Declare(
  entt
  URL https://github.com/skypjack/entt/archive/refs/tags/v4.0.0.tar.gz
  URL_HASH SHA256=32a2ff2c72cb047dfd57306006ef238820b70da7c6ce4e7e8a507ac63365212e
  SYSTEM
)
FetchContent_MakeAvailable(entt)

# MuJoCo, the physics engine the reinforcement learning trains the spider in
# (common/reinforcement-learning). The patch makes it a static library
# everywhere, as it is in a browser, and it fetches its own libraries with
# git. Its threads in a browser need headers GitHub Pages can't send.
set(MUJOCO_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
set(MUJOCO_BUILD_SIMULATE OFF CACHE BOOL "" FORCE)
set(MUJOCO_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(MUJOCO_BUILD_TESTS_WASM OFF CACHE BOOL "" FORCE)
set(MUJOCO_TEST_PYTHON_UTIL OFF CACHE BOOL "" FORCE)
set(MUJOCO_WASM_THREADS OFF CACHE BOOL "" FORCE)
# Without link-time optimisation, which leaves its static library in LLVM's
# bitcode, which the sanitizers' builds can't link.
set(MUJOCO_ENABLE_LTO OFF CACHE BOOL "" FORCE)
FetchContent_Declare(
  mujoco
  URL https://github.com/google-deepmind/mujoco/archive/refs/tags/4.1.0.tar.gz
  URL_HASH SHA256=9d99e3066fa5901b6cdaf98efd768779b1f6fff18d2f4765ee30f8e2f374b59e
  PATCH_COMMAND ${NANOMMO_PATCH} -p1 -i ${PROJECT_SOURCE_DIR}/tools/patches/mujoco-static.patch
  SYSTEM
)
FetchContent_MakeAvailable(mujoco)
# MuJoCo's header marks its functions as a shared library's unless told the
# library is static.
target_compile_definitions(mujoco PUBLIC MJ_STATIC)

# nlohmann/json, which the servers read their settings with, and HNE the
# spider's policy.
FetchContent_Declare(
  json
  URL https://github.com/nlohmann/json/releases/download/v3.12.0/json.tar.xz
  URL_HASH SHA256=42f6e95cad6ec532fd372391373363b62a14af6d771056dbfc86160e6dfff7aa
  SYSTEM
)
FetchContent_MakeAvailable(json)

# Hades Neural Engine, which trains the spider's policy with PPO
# (tools/reinforcement-learning/train.cc) and runs it in plain C++ (its PolicyNet, in
# hne_core). Training needs LibTorch, so it's built only when asked for.
option(NANOMMO_RL_TRAINING "Build the reinforcement learning trainer, with LibTorch" OFF)
set(HNE_BUILD_TRAINING ${NANOMMO_RL_TRAINING} CACHE BOOL "" FORCE)
FetchContent_Declare(
  hne
  URL https://github.com/nenuadrian/hades-neural-engine/archive/4109a65f874a823680456fa25172195c7c631da7.tar.gz
  URL_HASH SHA256=823e28c4c172ba2c70f9781b28739bfa6a47a72c0759f5b0864e30b46b6dad96
  SYSTEM
)
FetchContent_MakeAvailable(hne)

# meshoptimizer, which brings the hair grown from code down to as many
# triangles as a low-poly figure has (client/figures/hair.cc).
FetchContent_Declare(
  meshoptimizer
  URL https://github.com/zeux/meshoptimizer/archive/refs/tags/v1.3.tar.gz
  URL_HASH SHA256=ca4f47d451201593904b9e3067fa54b65db94bc34ab5173864950862b748a145
  SYSTEM
)
FetchContent_MakeAvailable(meshoptimizer)

# The rest are the servers' and the tools', which a browser and a phone don't
# run.
if(NOT NANOMMO_CLIENT_ONLY)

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
  URL https://github.com/yhirose/cpp-httplib/archive/refs/tags/v0.70.0.tar.gz
  URL_HASH SHA256=8692d235059c79e96967688f172e9db0ae3a3aebceeeadbe8606f28418775a48
  SYSTEM
)
FetchContent_MakeAvailable(httplib)

# smollerGraph, the graph database from its own series, for checking content as
# a graph (common/content/graph.h). Declared after Abseil and httplib, it builds
# with ours, TSan settings included, without its tests.
FetchContent_Declare(
  smollergraph
  URL https://github.com/nenuadrian/smollerGraph/archive/refs/tags/v0.21.0.tar.gz
  URL_HASH SHA256=fa5fbb8d72b38ca40a487baacb06ce182e3a4374c43147ad01cef0152ac2d975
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
# Android has no OpenSSL for apps, so the client's TLS gets one built with the
# NDK.
if(ANDROID)
  include(cmake/openssl-android.cmake)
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

add_subdirectory(common/protocol)
add_subdirectory(common/content)
add_subdirectory(common/terrain)
add_subdirectory(common/reinforcement-learning)
add_subdirectory(server)
add_subdirectory(client)
if(NOT NANOMMO_CLIENT_ONLY)
  add_subdirectory(gateway)
  add_subdirectory(tools/bot)
  add_subdirectory(tools/cheat)
  add_subdirectory(tools/cinema)
  add_subdirectory(tools/reinforcement-learning)
  # Programs of their own that link the client's library, nanommo_client_core.
  add_subdirectory(tools/sounds)
  add_subdirectory(tools/bench/client)
  add_subdirectory(tools/bench/spiders)
endif()
if(NANOMMO_FUZZ)
  add_subdirectory(tools/fuzz)
endif()

