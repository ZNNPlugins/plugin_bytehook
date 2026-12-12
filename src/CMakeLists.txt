set(CMAKE_POSITION_INDEPENDENT_CODE ON)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
add_compile_options($<$<COMPILE_LANGUAGE:CXX>:-fno-rtti>)
find_package(cxx REQUIRED CONFIG)
add_subdirectory(external)
set(ZNN_PLUGIN_SUPPORT_SOURCES
    process/self.cpp
    process/maps.cpp
    process/dup_maps.cpp
    process/bti.cpp
    process/code_patch.cpp
    process/code_protect.cpp
    process/code_write.cpp
    process/mem_query.cpp
    process/got_patch.cpp
    hook/plt_elf_maps.cpp
    hook/plt_elf_scan.cpp
    hook/plt_elf_aps2.cpp
)
add_library(zn_plugin_support STATIC ${ZNN_PLUGIN_SUPPORT_SOURCES})
target_compile_options(zn_plugin_support PRIVATE -fexceptions -funwind-tables)
target_include_directories(zn_plugin_support PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(zn_plugin_support PUBLIC cxx::cxx)

set(ZNN_COMMON_RUNTIME_LIBS log dl zn_plugin_support c++abi unwind)

set(ZNN_BYTEHOOK_INCLUDES
    ${CMAKE_CURRENT_SOURCE_DIR}/external/bytehook/bytehook/src/main/cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/external/bytehook/bytehook/src/main/cpp/include
    ${CMAKE_CURRENT_SOURCE_DIR}/external/bytehook/bytehook/src/main/cpp/third_party/bsd)
if (ANDROID_ABI STREQUAL "arm64-v8a" OR ANDROID_ABI STREQUAL "armeabi-v7a")
    list(APPEND ZNN_BYTEHOOK_INCLUDES
        ${CMAKE_CURRENT_SOURCE_DIR}/external/shadowhook/src/shadowhook/src/main/cpp/include)
endif ()
add_library(zn_plt_bytehook SHARED
    hook/backend/bytehook.cpp
    hook/plugin_bind.cpp
    "${ZNN_METADATA_DIR}/plt.cpp"
)
set_target_properties(zn_plt_bytehook PROPERTIES
    OUTPUT_NAME "plt_bytehook"
    LIBRARY_OUTPUT_DIRECTORY "${CMAKE_SOURCE_DIR}/dist/${ANDROID_ABI}"
)
set(version_script "${CMAKE_CURRENT_SOURCE_DIR}/hook/plt_plugin.map")
target_include_directories(zn_plt_bytehook PRIVATE
    ${ZNN_BYTEHOOK_INCLUDES}
)
target_link_libraries(zn_plt_bytehook PRIVATE bytehook ${ZNN_COMMON_RUNTIME_LIBS})
target_link_options(zn_plt_bytehook PRIVATE
    -Wl,-z,max-page-size=16384
    -Wl,-z,common-page-size=16384
    -Wl,--undefined=znn_plugin_metadata
    -Wl,-z,nodelete
    -Wl,--exclude-libs,ALL
    "-Wl,--version-script=${version_script}"
)
set_property(TARGET zn_plt_bytehook APPEND PROPERTY LINK_DEPENDS "${version_script}")
target_compile_options(zn_plt_bytehook PRIVATE -Wall -Wextra -fvisibility=hidden -fvisibility-inlines-hidden)
target_compile_options(zn_plt_bytehook PRIVATE -funwind-tables)
target_link_options(zn_plt_bytehook PRIVATE -Wl,--eh-frame-hdr)
if (CMAKE_STRIP)
    add_custom_command(TARGET zn_plt_bytehook POST_BUILD
        COMMAND "${CMAKE_STRIP}" --strip-unneeded "$<TARGET_FILE:zn_plt_bytehook>"
        VERBATIM)
endif ()

if (ANDROID_ABI STREQUAL "arm64-v8a" OR ANDROID_ABI STREQUAL "armeabi-v7a")
    target_compile_definitions(zn_plt_bytehook PRIVATE ZNN_BYTEHOOK_USES_SHADOWHOOK=1)
endif ()

add_custom_target(plugins ALL DEPENDS zn_plt_bytehook)
