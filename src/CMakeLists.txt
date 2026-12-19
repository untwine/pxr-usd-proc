configure_file(
    pxr/usdProc/pxr.h.in
    ${CMAKE_CURRENT_BINARY_DIR}/pxr/usdProc/pxr.h
    @ONLY
)

add_library(usdProc
    pxr/usdProc/generativeProcedural.cpp
    pxr/usdProc/tokens.cpp
)

target_include_directories(usdProc
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

# Compile features can only raise the effective standard, so this can't be
# undercut by a toolchain file that pre-sets CMAKE_CXX_STANDARD lower.
target_compile_features(usdProc PUBLIC cxx_std_17)

target_link_libraries(usdProc
    PUBLIC
        pxr::tf
        pxr::usd
        pxr::usdGeom
)

if(SKBUILD AND APPLE)
    set_target_properties(usdProc PROPERTIES INSTALL_RPATH "@loader_path")
elseif(SKBUILD AND NOT WIN32)
    set_target_properties(usdProc PROPERTIES INSTALL_RPATH "$ORIGIN")
elseif(NOT WIN32)
    set_target_properties(usdProc PROPERTIES INSTALL_RPATH_USE_LINK_PATH TRUE)
endif()

if(BUILD_PYTHON_BINDINGS)
    target_sources(usdProc
        PRIVATE
            pxr/usdProc/moduleDeps.cpp
    )

    target_link_libraries(usdProc
        PUBLIC
            pxr::boost-python
    )

    add_subdirectory(python)
endif()

if (ENABLE_PRECOMPILED_HEADERS)
    target_precompile_headers(usdProc
        PRIVATE
            pxr/usdProc/pch.h
    )
endif()

if(MSVC)
    target_compile_options(usdProc PRIVATE /bigobj)
endif()

set_target_properties(usdProc
    PROPERTIES
        POSITION_INDEPENDENT_CODE ON
        OUTPUT_NAME "PxrUsdProc"
)

target_compile_definitions(usdProc
    PRIVATE
        USDPROC_EXPORTS=1
        MFB_PACKAGE_MODULE=UsdProc
        MFB_PACKAGE_NAME=usdProc
        MFB_ALT_PACKAGE_NAME=usdProc
)

if(SKBUILD)
    set(_lib_prefix "../../.libs/")
    set(_build_dir "../pluginfo/usdProc/resources")
else()
    set(_lib_prefix "../../")
    set(_build_dir "usd/usdProc/resources")
endif()

set(PLUG_INFO_LIBRARY_PATH "${_lib_prefix}$<TARGET_FILE_NAME:usdProc>")
configure_file(pxr/usdProc/plugInfo.json plugInfo.json @ONLY)

file(
    GENERATE
    OUTPUT "$<TARGET_FILE_DIR:usdProc>/usd/usdProc/resources/plugInfo_$<CONFIG>.json"
    INPUT "${CMAKE_CURRENT_BINARY_DIR}/plugInfo.json"
)

# The schema registry reads generatedSchema.usda next to plugInfo.json.
add_custom_command(TARGET usdProc POST_BUILD
    COMMAND "${CMAKE_COMMAND}" -E copy_if_different
        "${CMAKE_CURRENT_SOURCE_DIR}/pxr/usdProc/generatedSchema.usda"
        "$<TARGET_FILE_DIR:usdProc>/usd/usdProc/resources/generatedSchema.usda"
)

install(
    FILES "$<TARGET_FILE_DIR:usdProc>/usd/usdProc/resources/plugInfo_$<CONFIG>.json"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/${_build_dir}"
    RENAME plugInfo.json
)

install(
    FILES pxr/usdProc/generatedSchema.usda
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/${_build_dir}"
)

install(
    FILES pxr/usdProc/schema.usda
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/${_build_dir}/usdProc"
)

target_sources(usdProc
    PUBLIC
        FILE_SET public_headers
        TYPE HEADERS
        BASE_DIRS
            ${CMAKE_CURRENT_SOURCE_DIR}
            ${CMAKE_CURRENT_BINARY_DIR}
        FILES
            ${CMAKE_CURRENT_BINARY_DIR}/pxr/usdProc/pxr.h
            pxr/usdProc/api.h
            pxr/usdProc/generativeProcedural.h
            pxr/usdProc/tokens.h
)

install(
    TARGETS usdProc EXPORT ${PROJECT_NAME}
    FILE_SET public_headers
    RUNTIME DESTINATION ${CMAKE_INSTALL_LIBDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

install(EXPORT ${PROJECT_NAME}
    FILE pxr-usd-proc-targets.cmake
    NAMESPACE pxr::
    DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/cmake/pxr-usd-proc
)
