# CMakeList.txt: projeto de CMake para MiniShaderCompiler, incluir origem e definir
# lógica específica a um projeto aqui.
#

# Adicione a origem ao executável deste projeto.

file(GLOB_RECURSE COMPILER_SRCS RELATIVE ${CMAKE_CURRENT_SOURCE_DIR} "src/*.cpp")
file(GLOB_RECURSE COMPILER_HDRS RELATIVE ${CMAKE_CURRENT_SOURCE_DIR} "src/*.hpp")

set(TARGET_NAME MiniShaderCompiler)

add_executable(${TARGET_NAME} ${COMPILER_SRCS} ${COMPILER_HDRS})
target_include_directories(${TARGET_NAME} PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>)
target_link_libraries(${TARGET_NAME} PUBLIC d3dcompiler)

set_property(TARGET MiniShaderCompiler PROPERTY CXX_STANDARD 20)

# TODO: Adicione testes e instale destinos, se necessário.
