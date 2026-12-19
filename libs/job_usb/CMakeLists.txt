cmake_minimum_required(VERSION 3.25)
project(JosephsOddBuilder_Usb
    VERSION 0.1
    DESCRIPTION "USB library for Joseph's Odd Builder"
    LANGUAGES CXX
)

set(JOBUSB_HEADERS
    job_usb_descriptor.h
    job_usb_location.h
    job_usb_strings.h
    job_usb_state.h
    job_usb_device.h

    job_usb_udev.h

    job_usb_parser.h

    job_usb_monitor.h

    job_usb.h
)

set(JOBUSB_SOURCES
    job_usb_descriptor.cpp
    job_usb_location.cpp
    job_usb_strings.cpp
    job_usb_state.cpp
    job_usb_device.cpp

    job_usb_udev.cpp

    job_usb_parser.cpp

    job_usb_monitor.cpp

    job_usb.cpp
)

set(JOBUSB_DB_HEADERS
    job_usb_id_line_kernel.h
    job_usb_id_cursor.h
    job_usb_id_grammar.h
    job_usb_id_database.h
)

set(JOBUSB_DB_SOURCES
    job_usb_id_cursor.cpp
    job_usb_id_grammar.cpp
    job_usb_id_database.cpp
)

set(JOBUSB_COMPILE_THIS
    ${JOBUSB_HEADERS}       ${JOBUSB_SOURCES}
    ${JOBUSB_DB_HEADERS}    ${JOBUSB_DB_SOURCES}
)

set(JOBUSB_EXPORT ${CMAKE_CURRENT_BINARY_DIR}/jobusb_export.h)

if(BUILD_SHARED_LIBS)
    add_library(JosephsOddBuilder_Usb SHARED ${JOBUSB_COMPILE_THIS})
else()
    add_library(JosephsOddBuilder_Usb STATIC ${JOBUSB_COMPILE_THIS})
    target_compile_definitions(JosephsOddBuilder_Usb PUBLIC JOBUSB_STATIC_DEFINE)
endif()
add_library(Job::Usb ALIAS JosephsOddBuilder_Usb)

generate_export_header(JosephsOddBuilder_Usb
    BASE_NAME JOBUSB
    EXPORT_FILE_NAME "${JOBUSB_EXPORT}"
)

target_compile_options(JosephsOddBuilder_Usb PRIVATE
    -freflection
    -fcontracts
)

target_link_options(JosephsOddBuilder_Usb PRIVATE
    -fcontracts
)

set_target_properties(JosephsOddBuilder_Usb PROPERTIES
    EXPORT_NAME Usb
    VERSION ${PROJECT_VERSION}
    SOVERSION ${PROJECT_VERSION_MAJOR}
    OUTPUT_NAME "JobUsb"
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
    CXX_VISIBILITY_PRESET hidden
    VISIBILITY_INLINES_HIDDEN ON
)

target_link_libraries(JosephsOddBuilder_Usb
    PUBLIC
        Job::Core
        Job::Threads
        Job::IO
    PRIVATE
        PkgConfig::LibUsb
        PkgConfig::LibUdev
        Threads::Threads
        atomic
)

target_include_directories(JosephsOddBuilder_Usb PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_usb>

    ## export file
    $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
)

install(TARGETS JosephsOddBuilder_Usb
    EXPORT JobUsbTargets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(FILES ${JOBUSB_EXPORT}     DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_usb)
install(FILES ${JOBUSB_HEADERS}    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_usb)
install(FILES ${JOBUSB_DB_HEADERS} DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_usb)

# [pkgconfig]
set(JOBUSB_PC_CFLAGS "")
if(NOT BUILD_SHARED_LIBS)
    set(JOBUSB_PC_CFLAGS "-DJOBUSB_STATIC_DEFINE")
endif()

set(PKGCONFIG_INSTALL_DIR "${CMAKE_INSTALL_LIBDIR}/pkgconfig")
set(PKGCONFIG_FILE "${CMAKE_CURRENT_BINARY_DIR}/JobUsb.pc")
configure_file("${CMAKE_CURRENT_SOURCE_DIR}/JobUsb.pc.in" "${PKGCONFIG_FILE}" @ONLY)
install(FILES "${PKGCONFIG_FILE}" DESTINATION "${PKGCONFIG_INSTALL_DIR}")

# [Cmake packaging]
set(JOBUSB_CMAKE_INSTALL ${CMAKE_INSTALL_LIBDIR}/cmake/JobUsb)

install(EXPORT JobUsbTargets
    FILE JobUsbTargets.cmake
    NAMESPACE Job::
    DESTINATION "${JOBUSB_CMAKE_INSTALL}"
)

set(JOBUSB_VERSION_FILE "${CMAKE_CURRENT_BINARY_DIR}/JobUsbConfigVersion.cmake")
write_basic_package_version_file(
    "${JOBUSB_VERSION_FILE}"
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)
install(FILES ${JOBUSB_VERSION_FILE} DESTINATION ${JOBUSB_CMAKE_INSTALL})

set(JOBUSB_CONFIG_FILE ${CMAKE_CURRENT_BINARY_DIR}/JobUsbConfig.cmake)
configure_package_config_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/JobUsbConfig.cmake.in"
    "${JOBUSB_CONFIG_FILE}"
    INSTALL_DESTINATION "${JOBUSB_CMAKE_INSTALL}"
)
install(FILES ${JOBUSB_CONFIG_FILE} DESTINATION ${JOBUSB_CMAKE_INSTALL})