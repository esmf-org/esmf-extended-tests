################################################################################
# Configuration  step:           cmake -S . -B ./build
# Build step:                    cmake --build ./build -v
# Execution step:                mpirun -np 8  ./build/ESMCXX_HelloWorld
# Clean-up step:                 rm -rf ./build PET*
################################################################################

cmake_minimum_required(VERSION 3.22)

# Project
project(ESMCXX_HelloWorld_CMake
        VERSION 1.0
        LANGUAGES Fortran CXX C
        )

# Find ESMF
find_package(ESMF 9.0.0 REQUIRED)

# Executable
add_executable(ESMCXX_HelloWorld ESMCXX_HelloWorld.C)

# Executable depends on ESMF
target_link_libraries(ESMCXX_HelloWorld ESMF::ESMC)
