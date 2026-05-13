cmake_minimum_required(VERSION 3.15 FATAL_ERROR)
project(icodeco)

# Based on https://github.com/kupiqu/SierraBreezeEnhanced/blob/master/CMakeLists.txt
# from Sierra Breeze Enhanced

set(PROJECT_VERSION "1.0.0")
set(PROJECT_VERSION_MAJOR 0)

include(WriteBasicConfigVersionFile)
include(FeatureSummary)

set(QT_MAJOR_VERSION 6)
set(QT_MIN_VERSION "6.6.0")
set(KF6_MIN_VERSION "6.0.0")
set(KDE_COMPILERSETTINGS_LEVEL "5.82")

find_package(ECM ${KF6_MIN_VERSION} REQUIRED NO_MODULE)

set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} "${CMAKE_SOURCE_DIR}/cmake/Modules")

set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} ${ECM_MODULE_PATH}
                      ${ECM_KDE_MODULE_DIR} ${CMAKE_SOURCE_DIR}/cmake)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(ECMInstallIcons)
include(KDEInstallDirs6)
include(KDECMakeSettings)
include(KDECompilerSettings NO_POLICY_SCOPE)
include(GenerateExportHeader)
include(KDEClangFormat)
# include(GtkUpdateIconCache)

find_package(KDecoration3 REQUIRED)
set(BREEZE_KDECORATION_PLUGIN_ID "org.kde.icodeco")

if(NOT WIN32 AND NOT APPLE)
  find_package(KF6KCMUtils ${KF6_MIN_VERSION})
  set_package_properties(
    KF6KCMUtils PROPERTIES
    TYPE REQUIRED
    DESCRIPTION "Helps create configuration modules"
    PURPOSE
      "KCMUtils used for the configuration modules or the decoration and Qt Style"
  )
endif()

# old stuff
add_definitions(-DTRANSLATION_DOMAIN="breeze_kwin_deco")

find_package(
  KF6 ${KF6_MIN_VERSION} REQUIRED COMPONENTS IconThemes CoreAddons GuiAddons
                                             ConfigWidgets WindowSystem I18n)
find_package(Qt${QT_MAJOR_VERSION} ${QT_MIN_VERSION} CONFIG REQUIRED
             COMPONENTS Core Gui Widgets DBus)

# ################ configuration #################
configure_file(config-breeze.h.cmake
               ${CMAKE_CURRENT_BINARY_DIR}/config-breeze.h)

# ################ includes #################
add_subdirectory(libicodecocommon)

# ################ newt target #################
# plugin classes
set(icodeco_SRCS
    breezebutton.cpp
    breezedecoration.cpp
    breezesettingsprovider.cpp
    breezeexceptionlist.cpp
    libicodecocommon/breezeboxshadowrenderer.cpp
)

kconfig_add_kcfg_files(icodeco_SRCS breezesettings.kcfgc)

# config classes they are kept separately because they might move in a separate
# library in the future
set(icodeco_config_SRCS
    config/breezeconfigwidget.cpp config/breezedetectwidget.cpp
    config/breezeexceptiondialog.cpp config/breezeexceptionlistwidget.cpp
    config/breezeexceptionmodel.cpp config/breezeitemmodel.cpp)

set(icodeco_config_PART_FORMS
    config/ui/breezeconfigurationui.ui
    config/ui/breezeexceptiondialog.ui config/ui/breezeexceptionlistwidget.ui)

ki18n_wrap_ui(icodeco_config_PART_FORMS_HEADERS
              ${icodeco_config_PART_FORMS})

# build library
add_library(
  icodeco MODULE
  ${icodeco_SRCS} ${icodeco_config_SRCS}
  ${icodeco_config_PART_FORMS_HEADERS})

set_target_properties(icodeco PROPERTIES
    OUTPUT_NAME org.kde.icodeco
)

target_link_libraries(
  icodeco
  PUBLIC Qt6::Core Qt6::Gui Qt6::DBus
  PRIVATE
        icodecocommon6
        Qt6::DBus
        KF6::CoreAddons
        KF6::ConfigGui
        KF6::ConfigCore
        KF6::KCMUtils
        KF6::WindowSystem
        KF6::GuiAddons
        KF6::I18n
        KF6::IconThemes
        KDecoration3::KDecoration
        KF6::ColorScheme
)

install(TARGETS icodeco
        DESTINATION ${KDE_INSTALL_PLUGINDIR}/${KDECORATION_PLUGIN_DIR})
# install(FILES config/icodecoconfig.desktop DESTINATION
# ${SERVICES_INSTALL_DIR})
#kcmutils_generate_desktop_file(icodeco)

# install(TARGETS breezedecoration DESTINATION
# ${PLUGIN_INSTALL_DIR}/org.kde.kdecoration2) install(FILES
# config/breezedecorationconfig.desktop DESTINATION  ${SERVICES_INSTALL_DIR})

add_subdirectory(config)
