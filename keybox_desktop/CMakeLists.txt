cmake_minimum_required(VERSION 3.26)
project(keybox)

set(CMAKE_CXX_STANDARD 17)
find_package(Qt6 COMPONENTS Core Widgets Svg REQUIRED)

if(APPLE)
    get_target_property(_qt_gui_type Qt6::Gui TYPE)
    if(_qt_gui_type STREQUAL "SHARED_LIBRARY" AND TARGET WrapOpenGL::WrapOpenGL)
        set(_keybox_macos_sdk "${CMAKE_OSX_SYSROOT}")
        if(NOT _keybox_macos_sdk OR NOT IS_ABSOLUTE "${_keybox_macos_sdk}")
            find_program(_keybox_xcrun xcrun)
            if(_keybox_xcrun)
                if(_keybox_macos_sdk)
                    execute_process(
                            COMMAND "${_keybox_xcrun}" --sdk "${_keybox_macos_sdk}" --show-sdk-path
                            OUTPUT_VARIABLE _keybox_macos_sdk
                            OUTPUT_STRIP_TRAILING_WHITESPACE
                            RESULT_VARIABLE _keybox_xcrun_result
                            ERROR_QUIET
                    )
                else()
                    execute_process(
                            COMMAND "${_keybox_xcrun}" --show-sdk-path
                            OUTPUT_VARIABLE _keybox_macos_sdk
                            OUTPUT_STRIP_TRAILING_WHITESPACE
                            RESULT_VARIABLE _keybox_xcrun_result
                            ERROR_QUIET
                    )
                endif()
                if(NOT _keybox_xcrun_result EQUAL 0)
                    set(_keybox_macos_sdk "")
                endif()
            endif()
        endif()

        if(_keybox_macos_sdk AND NOT EXISTS "${_keybox_macos_sdk}/System/Library/Frameworks/AGL.framework")
            get_target_property(_wrap_opengl_libraries WrapOpenGL::WrapOpenGL INTERFACE_LINK_LIBRARIES)
            set(_keybox_filtered_opengl_libraries "")
            foreach(_library IN LISTS _wrap_opengl_libraries)
                if(NOT _library STREQUAL "-framework AGL" AND NOT _library MATCHES "(^|/)AGL\\.framework(/|$)")
                    list(APPEND _keybox_filtered_opengl_libraries "${_library}")
                endif()
            endforeach()
            set_property(TARGET WrapOpenGL::WrapOpenGL PROPERTY INTERFACE_LINK_LIBRARIES "${_keybox_filtered_opengl_libraries}")
        endif()
    endif()
endif()

set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTORCC ON)

set(Boost_USE_STATIC_LIBS ON)
find_package(Boost REQUIRED unit_test_framework filesystem)

find_package(OpenSSL REQUIRED)


add_executable(keyboxd main.cpp
        MainWindow.cpp
        MainWindow.h
        resouces.qrc
        CPwdEntryDlg.cpp
        CPwdEntryDlg.h
        CPasswordBox.cpp
        CPasswordBox.h
        CKBModel.cpp
        CKBModel.h
        CPrimaryPasswordDlg.cpp
        CPrimaryPasswordDlg.h
        CPwdEntryTableView.cpp
        CPwdEntryTableView.h
        CPwdGeneratorDlg.cpp
        CPwdGeneratorDlg.h
        CSettings.cpp
        CSettings.h
        CPwdGroupListView.cpp
        CPwdGroupListView.h
        CPwdGroupDlg.cpp
        CPwdGroupDlg.h
        CSyncSettingDlg.h
        CSyncSettingDlg.cpp
        CSyncDlg.cpp
        CSyncDlg.h
        CNewClientDlg.cpp
        CNewClientDlg.h
)

target_link_libraries(
        keyboxd
        Qt6::Core
        Qt6::Widgets
        Qt6::Svg
        utilities
        Boost::filesystem
)