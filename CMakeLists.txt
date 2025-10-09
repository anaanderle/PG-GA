cmake_minimum_required(VERSION 3.16)
project(PG2025-2 VERSION 1.0.0 LANGUAGES C CXX)

# ============================================================================
# Configurações globais
# ============================================================================
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Binários em build/bin
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

# Saída colorida (GCC/Clang)
option(FORCE_COLORED_OUTPUT "Always produce ANSI-colored output (GNU/Clang only)." ON)
if(FORCE_COLORED_OUTPUT)
    if(CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
        add_compile_options(-fdiagnostics-color=always)
    elseif(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
        add_compile_options(-fcolor-diagnostics)
    endif()
endif()

# ============================================================================
# Dependências
# ============================================================================
include(FetchContent)

# GLFW
FetchContent_Declare(
    glfw
    GIT_REPOSITORY https://github.com/glfw/glfw.git
    GIT_TAG 3.4
    GIT_SHALLOW TRUE
)
set(GLFW_BUILD_DOCS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(glfw)

# GLM
FetchContent_Declare(
    glm
    GIT_REPOSITORY https://github.com/g-truc/glm.git
    GIT_TAG 1.0.1
    GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(glm)

# STB (header-only)
FetchContent_Declare(
    stb
    GIT_REPOSITORY https://github.com/nothings/stb.git
    GIT_TAG master
    GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(stb)

# OpenGL
find_package(OpenGL REQUIRED)

# ============================================================================
# GLAD (arquivo local)
# ============================================================================
set(GLAD_INCLUDE_DIR "${CMAKE_SOURCE_DIR}/include")
set(GLAD_C_FILE "${CMAKE_SOURCE_DIR}/Common/glad.c")

if(NOT EXISTS "${GLAD_C_FILE}")
    message(FATAL_ERROR
        "GLAD não encontrado!\n"
        "Baixe em: https://glad.dav1d.de/\n"
        " - Headers em: include/glad/\n"
        " - glad.c em: Common/")
endif()

add_library(glad STATIC ${GLAD_C_FILE})
target_include_directories(glad PUBLIC ${GLAD_INCLUDE_DIR})

# ============================================================================
# Biblioteca do projeto (engine)
# ============================================================================
add_library(GameEngine STATIC
    src/Sprite.cpp
    src/Texture.cpp
)

target_include_directories(GameEngine PUBLIC
    ${CMAKE_SOURCE_DIR}/src
    ${CMAKE_SOURCE_DIR}/include
    ${GLAD_INCLUDE_DIR}
    ${stb_SOURCE_DIR}
)

target_link_libraries(GameEngine PUBLIC
    glad
    glfw
    glm::glm
    OpenGL::GL
)

# ============================================================================
# Executável principal
# ============================================================================
add_executable(Game
    src/Game.cpp
)

target_link_libraries(Game PRIVATE GameEngine)

# Copiar assets após build
add_custom_command(TARGET Game POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
            ${CMAKE_SOURCE_DIR}/assets
            ${CMAKE_RUNTIME_OUTPUT_DIRECTORY}/assets
    COMMENT "Copiando assets para ${CMAKE_RUNTIME_OUTPUT_DIRECTORY}/assets"
)

# ============================================================================
# Warnings por compilador
# ============================================================================
if(MSVC)
    target_compile_options(Game PRIVATE /W4 /wd4996)
    target_compile_definitions(Game PRIVATE _CRT_SECURE_NO_WARNINGS)
else()
    target_compile_options(Game PRIVATE -Wall -Wextra -Wpedantic)
endif()

# ============================================================================
# Informações do build
# ============================================================================
message(STATUS "=========================================")
message(STATUS "Projeto: ${PROJECT_NAME} v${PROJECT_VERSION}")
message(STATUS "Compilador: ${CMAKE_CXX_COMPILER_ID} ${CMAKE_CXX_COMPILER_VERSION}")
message(STATUS "C++ Standard: ${CMAKE_CXX_STANDARD}")
message(STATUS "Build Type: ${CMAKE_BUILD_TYPE}")
message(STATUS "Output Directory: ${CMAKE_RUNTIME_OUTPUT_DIRECTORY}")
message(STATUS "=========================================")

# ============================================================================
# Exercícios opcionais
# ============================================================================
option(BUILD_EXERCISES "Compilar exercícios em src/Exercicios/*" OFF)
if(BUILD_EXERCISES)
    set(EXERCISES
        Exercicios/HelloTriangle
        Exercicios/HelloOrtho
        Exercicios/HelloTransforms
        Exercicios/HelloTransformsHardCoded
        Exercicios/Lista1/Ex5
        Exercicios/Lista1/Ex8
        Exercicios/HelloClasses
        Exercicios/HelloTexture
        Exercicios/HelloSprites
    )

    foreach(EXERCISE ${EXERCISES})
        get_filename_component(EXE_NAME ${EXERCISE} NAME)
        file(GLOB EXE_SOURCES src/${EXERCISE}/*.cpp)
        if(EXE_SOURCES)
            add_executable(${EXE_NAME} ${EXE_SOURCES})
            target_link_libraries(${EXE_NAME} PRIVATE GameEngine)
            message(STATUS "Adicionado exercício: ${EXE_NAME}")
        endif()
    endforeach()
endif()
