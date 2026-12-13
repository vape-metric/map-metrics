# fork: cilantro is found, not fetched: install it and pass its prefix in CMAKE_PREFIX_PATH. Build it with
# -DBUILD_SHARED_LIBS=OFF -DBUILD_EXAMPLES=OFF -DCMAKE_POSITION_INDEPENDENT_CODE=ON -DENABLE_NATIVE_BUILD_OPTIMIZATIONS=OFF:
# an Eigen built for -march=native breaks the module's alignment, and the module aborts with a double free at exit.
find_package(cilantro REQUIRED)
set(cilantro_LIBRARIES cilantro CACHE INTERNAL "" FORCE)  # the exported target carries its include dirs
