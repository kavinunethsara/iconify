set(breezedecoration_config_SRCS
    ../breezeexceptionlist.cpp
    breezeconfigwidget.cpp
    breezedetectwidget.cpp
    breezeexceptiondialog.cpp
    breezeexceptionlistwidget.cpp
    breezeexceptionmodel.cpp
    breezeitemmodel.cpp)
ki18n_wrap_ui(
  breezedecoration_config_SRCS ui/breezeconfigurationui.ui
  ui/breezeexceptiondialog.ui ui/breezeexceptionlistwidget.ui)

kcoreaddons_add_plugin(
  kcm_icodecodecoration SOURCES kcm_icodecodecoration.cpp
  ${breezedecoration_config_SRCS} INSTALL_NAMESPACE
  "${KDECORATION_KCM_PLUGIN_DIR}")
kconfig_add_kcfg_files(kcm_icodecodecoration
                       ../breezesettings.kcfgc)
target_include_directories(kcm_icodecodecoration
                           PRIVATE ${CMAKE_SOURCE_DIR} ${CMAKE_BINARY_DIR})
target_link_libraries(
  kcm_icodecodecoration
  PUBLIC Qt6::Core Qt6::Gui Qt6::DBus Qt6::Widgets
  PRIVATE KF6::ConfigCore KF6::CoreAddons KF6::GuiAddons KF6::I18n KF6::IconThemes
          KF6::KCMUtils KF6::WindowSystem)
kcmutils_generate_desktop_file(kcm_icodecodecoration)
