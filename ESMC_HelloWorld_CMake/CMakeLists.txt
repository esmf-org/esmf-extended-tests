################################################################################
# Configuration  step:           cmake -S . -B ./build
# Build step:                    cmake --build ./build -v
# Execution step:                mpirun -np 8  ./build/ESMC_HelloWorld
# Clean-up step:                 rm -rf ./build PET*
################################################################################

cmake_minimum_required(VERSION 3.22)

# Project
project(ESMC_HelloWorld_CMake
        VERSION 1.0
        LANGUAGES Fortran CXX C
        )

# Find ESMF
find_package(ESMF 9.0.0 REQUIRED)

# Executable
add_executable(ESMC_HelloWorld ESMC_HelloWorld.c)

# Executable depends on ESMF
target_link_libraries(ESMC_HelloWorld ESMF::ESMC)

# Support C99 standard
set_target_properties(ESMC_HelloWorld PROPERTIES C_STANDARD 99)
