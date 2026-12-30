# Fverb as a WCLAP. The original has no editor, so it gets the kit's. See docs/dpf.md and docs/page.md in circuit-forge
cmake_minimum_required(VERSION 3.25)
project(fverb VERSION 0.1.0 LANGUAGES C CXX ASM)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CIRCUIT_FORGE "${CMAKE_CURRENT_LIST_DIR}/../../circuit-forge" CACHE PATH "circuit-forge checkout")

set(ROOT "${CMAKE_CURRENT_LIST_DIR}/..")
set(PLUGIN "${ROOT}/plugins/fverb")
set(CIRCUIT_FORGE_DPF "${ROOT}/dpf")
include("${CIRCUIT_FORGE}/cmake/circuit-forge-dpf.cmake")

set(BUNDLE "${CMAKE_BINARY_DIR}/fverb.wclap")
# Without -ffast-math, which the original's own build has: the guards against infinity and not-a-number need it off
add_executable(fverb
    "${PLUGIN}/PluginFverb.cpp"
    "${PLUGIN}/dsp/Fverb.cpp"
    "${ROOT}/sources/WDLex/resampleMOD.cpp")
target_include_directories(fverb PRIVATE "${PLUGIN}" "${ROOT}/sources" "${ROOT}/thirdparty/WDL"
    "${ROOT}/thirdparty/DISTRHO/sources" "${ROOT}/thirdparty/blink")
target_compile_definitions(fverb PRIVATE WDL_RESAMPLE_TYPE=float WDL_RESAMPLE_RATIONAL
    WCLAP_DPF_VERSION="${PROJECT_VERSION}"
    WCLAP_DPF_DESCRIPTION="Stereo plate reverb after Jon Dattorro")
circuit_forge_page(fverb BUNDLE "${BUNDLE}")
circuit_forge_dpf_module(fverb BUNDLE "${BUNDLE}" INFO "${PLUGIN}")
