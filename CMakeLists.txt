# CMakeLists.txt
# -------------------------------------------------------------------
# Configuration CMake simple pour PC-Hardware-Info.
#
# Pour l'utiliser (voir le README pour le detail) :
#   cmake -B build
#   cmake --build build
# -------------------------------------------------------------------

cmake_minimum_required(VERSION 3.10)
project(PC-Hardware-Info CXX)

# On utilise le standard C++14 (le code est C++11, mais C++14 est
# mieux supporte par tous les compilateurs reissants, dont MSVC
# qui ne supporte plus C++11).
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# On cree l'executable a partir de tous les fichiers .cpp du projet.
add_executable(PC-Hardware-Info
    src/main.cpp
    src/CPU.cpp
    src/RAM.cpp
    src/Storage.cpp
    src/GPU.cpp
    src/System.cpp
    src/Report.cpp
)

# Sur Windows, on lie les bibliotheques qui contiennent les fonctions
# de l'API Windows utilisees :
#   - kernel32  : memoire, disques, processeur
#   - advapi32  : registre Windows
if(WIN32)
    target_link_libraries(PC-Hardware-Info PRIVATE kernel32 advapi32)
endif()
