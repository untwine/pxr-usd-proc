add_library(pyUsdProc SHARED
    module.cpp
    wrapGenerativeProcedural.cpp
    wrapTokens.cpp
)

set_target_properties(pyUsdProc
    PROPERTIES
        PREFIX ""
        OUTPUT_NAME _usdProc
        RUNTIME_OUTPUT_DIRECTORY "$<CONFIG>/pxr/UsdProc"
        LIBRARY_OUTPUT_DIRECTORY "$<CONFIG>/pxr/UsdProc"
        ARCHIVE_OUTPUT_DIRECTORY "$<CONFIG>/pxr/UsdProc"
        POSITION_INDEPENDENT_CODE ON
)

target_include_directories(pyUsdProc
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

target_link_libraries(pyUsdProc
    PUBLIC
        usdProc
        pxr::boost-python
)

if(NOT WIN32)
    set(_rpath_prefix "$ORIGIN")
    if(APPLE)
        set(_rpath_prefix "@loader_path")
    endif()

    if(SKBUILD)
        set(_pyUsdProc_rpath "${_rpath_prefix}/../.libs")
    else()
        file(RELATIVE_PATH _pyUsdProc_libdir_rel
            "${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_PYTHON_LIBDIR}/pxr/UsdProc"
            "${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_LIBDIR}"
        )
        set(_pyUsdProc_rpath "${_rpath_prefix}/${_pyUsdProc_libdir_rel}")
    endif()

    set_target_properties(pyUsdProc PROPERTIES INSTALL_RPATH "${_pyUsdProc_rpath}")
    if(NOT SKBUILD)
        set_target_properties(pyUsdProc PROPERTIES INSTALL_RPATH_USE_LINK_PATH TRUE)
    endif()
endif()

if(WIN32)
    set_target_properties(pyUsdProc PROPERTIES SUFFIX ".pyd")
elseif(APPLE)
    set_target_properties(pyUsdProc PROPERTIES SUFFIX ".so")
endif()

if(MSVC)
    target_compile_options(pyUsdProc PRIVATE /bigobj)
endif()

target_compile_definitions(
    pyUsdProc
    PRIVATE
        BOOST_BIND_GLOBAL_PLACEHOLDERS
        BOOST_PYTHON_NO_PY_SIGNATURES
        MFB_PACKAGE_MODULE=UsdProc
        MFB_PACKAGE_NAME=usdProc
        MFB_ALT_PACKAGE_NAME=usdProc
)

file(
    GENERATE
    OUTPUT "$<TARGET_FILE_DIR:pyUsdProc>/__init__.py"
    INPUT "__init__.py"
)

install(
    TARGETS pyUsdProc EXPORT ${PROJECT_NAME}
    LIBRARY DESTINATION ${CMAKE_INSTALL_PYTHON_LIBDIR}/pxr/UsdProc
    RUNTIME DESTINATION ${CMAKE_INSTALL_PYTHON_LIBDIR}/pxr/UsdProc
)
install(
    FILES __init__.py
    DESTINATION ${CMAKE_INSTALL_PYTHON_LIBDIR}/pxr/UsdProc
)
