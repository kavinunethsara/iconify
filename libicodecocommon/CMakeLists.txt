# Based on https://github.com/kupiqu/SierraBreezeEnhanced/blob/master/libbreezecommon/CMakeLists.txt
# from Sierra Breeze Enhanced
# ################ dependencies #################
# Qt/KDE
find_package(Qt6 REQUIRED CONFIG COMPONENTS Widgets)

# ################ configuration #################
 configure_file(config-icodecocommon.h.cmake
               ${CMAKE_CURRENT_BINARY_DIR}/config-icodecocommon.h)

# ################ breezestyle target #################
set(icodecocommon_LIB_SRCS breezeboxshadowrenderer.cpp)

add_library(icodecocommon6 ${icodecocommon_LIB_SRCS})

generate_export_header(icodecocommon6 BASE_NAME icodecocommon
                    EXPORT_FILE_NAME icodecocommon_export.h)

target_link_libraries(icodecocommon6 PUBLIC Qt6::Core Qt6::Gui)

 set_target_properties(
  icodecocommon6 PROPERTIES VERSION ${PROJECT_VERSION}
                                         SOVERSION ${PROJECT_VERSION_MAJOR})

install(TARGETS icodecocommon6 ${INSTALL_TARGETS_DEFAULT_ARGS}
    LIBRARY NAMELINK_SKIP)
