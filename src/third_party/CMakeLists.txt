add_subdirectory(cxxurl)
add_subdirectory(win32-compat)

if(NOT TARGET dep_blake3)
  add_subdirectory(blake3)
endif()
if(NOT TARGET dep_fmt)
  add_subdirectory(fmt)
endif()
if(NOT TARGET dep_tlexpected)
  add_subdirectory(tl-expected)
endif()

include(FetchContent)
FetchContent_Declare(
  reflectcpp
  GIT_REPOSITORY https://github.com/clockblocker/reflect-cpp.git
  GIT_TAG upstream-queue-for-build-cmake
)
FetchContent_MakeAvailable(reflectcpp)
