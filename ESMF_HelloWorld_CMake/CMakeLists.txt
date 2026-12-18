################################################################################
# Configuration  step:           cmake -S . -B ./build
# Build step:                    cmake --build ./build -v
# Execution step:                mpirun -np 8  ./build/ESMF_HelloWorld
# Clean-up step:                 rm -rf ./build PET*
################################################################################

cmake_minimum_required(VERSION 3.22)

# Project
project(ESMF_HelloWorld_CMake
        VERSION 1.0
        LANGUAGES Fortran CXX C
        )

# Find ESMF
find_package(ESMF 9.0.0 REQUIRED)

# Executable
add_executable(ESMF_HelloWorld ESMF_HelloWorld.F90)

# Executable depends on ESMF
target_link_libraries(ESMF_HelloWorld ESMF::ESMF)
