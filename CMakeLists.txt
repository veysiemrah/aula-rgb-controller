cmake_minimum_required(VERSION 3.16)
project(F87Control
    VERSION 0.1.0
    LANGUAGES C
)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
add_compile_options(-Wall -Wextra -Wno-unused-parameter)

enable_testing()
add_executable(test_device tests/test_device.c)
target_link_libraries(test_device PRIVATE f87)
add_test(NAME device_tests COMMAND test_device)

find_package(Threads REQUIRED)
add_executable(test_ring_buffer tests/test_ring_buffer.c lib/src/ring_buffer.c)
target_include_directories(test_ring_buffer PRIVATE lib/src lib/include)
target_link_libraries(test_ring_buffer Threads::Threads)
add_test(NAME ring_buffer_tests COMMAND test_ring_buffer)

find_package(PkgConfig REQUIRED)
pkg_check_modules(PULSE libpulse-simple)

add_executable(test_spectrum tests/test_spectrum.c lib/src/spectrum.c)
target_include_directories(test_spectrum PRIVATE lib/src lib/include vendor/kissfft)
target_link_libraries(test_spectrum kissfft m)
target_compile_definitions(test_spectrum PRIVATE F87_HAS_AUDIO=1)
add_test(NAME spectrum_tests COMMAND test_spectrum)

add_executable(test_sensor tests/test_sensor.c lib/src/sensor.c)
target_include_directories(test_sensor PRIVATE lib/src lib/include)
target_link_libraries(test_sensor Threads::Threads)
add_test(NAME sensor_tests COMMAND test_sensor)

pkg_check_modules(SYSTEMD libsystemd)
if(SYSTEMD_FOUND)
    add_executable(test_daemon tests/test_daemon.c)
    target_link_libraries(test_daemon PRIVATE f87)
    add_test(NAME daemon_tests COMMAND test_daemon)
endif()

pkg_check_modules(JSON_C json-c)
pkg_check_modules(LIBUSB libusb-1.0)
if(JSON_C_FOUND)
    add_executable(test_profile tests/test_profile.c daemon/src/profile_manager.c)
    target_include_directories(test_profile PRIVATE daemon/src ${JSON_C_INCLUDE_DIRS})
    target_link_libraries(test_profile PRIVATE ${JSON_C_LIBRARIES})
    add_test(NAME profile_tests COMMAND test_profile)
endif()

if(JSON_C_FOUND AND LIBUSB_FOUND)
    add_executable(test_sensor_config tests/test_sensor_config.c
                   lib/src/sensor_config.c lib/src/sensor.c lib/src/protocol.c lib/src/logger.c)
    target_include_directories(test_sensor_config PRIVATE lib/include lib/src
                               ${JSON_C_INCLUDE_DIRS} ${LIBUSB_INCLUDE_DIRS})
    target_link_libraries(test_sensor_config PRIVATE ${JSON_C_LIBRARIES} ${LIBUSB_LIBRARIES})
    target_compile_definitions(test_sensor_config PRIVATE F87_HAS_JSON=1)
    add_test(NAME sensor_config_tests COMMAND test_sensor_config)
endif()

add_executable(test_logger tests/test_logger.c lib/src/logger.c)
target_include_directories(test_logger PRIVATE lib/src lib/include)
if(SYSTEMD_FOUND)
    target_include_directories(test_logger PRIVATE ${SYSTEMD_INCLUDE_DIRS})
    target_link_libraries(test_logger PRIVATE ${SYSTEMD_LIBRARIES})
    target_compile_definitions(test_logger PRIVATE F87_HAS_JOURNAL=1)
endif()
add_test(NAME logger_tests COMMAND test_logger)

add_executable(test_hidraw tests/test_hidraw.c lib/src/hidraw.c)
target_include_directories(test_hidraw PRIVATE lib/src)
target_compile_options(test_hidraw PRIVATE -Wno-format-truncation)
add_test(NAME hidraw_tests COMMAND test_hidraw)

add_executable(test_error_history tests/test_error_history.c daemon/src/error_history.c)
target_include_directories(test_error_history PRIVATE daemon/src lib/include lib/src)
target_link_libraries(test_error_history Threads::Threads)
add_test(NAME error_history_tests COMMAND test_error_history)

include(GNUInstallDirs)

# Let the installed programs find libf87 even when the install prefix's
# library dir isn't on the loader's search path (e.g. /usr/local/lib on
# Arch). Skipped for system dirs like /usr/lib, where it isn't needed.
list(FIND CMAKE_C_IMPLICIT_LINK_DIRECTORIES "${CMAKE_INSTALL_FULL_LIBDIR}" _f87_libdir_is_system)
if(_f87_libdir_is_system EQUAL -1)
    set(CMAKE_INSTALL_RPATH "${CMAKE_INSTALL_FULL_LIBDIR}")
endif()

option(BUILD_CLI "Build the f87ctl command-line tool" ON)
option(BUILD_GUI "Build the f87control GTK4 GUI application" OFF)
option(BUILD_DAEMON "Build the f87d D-Bus daemon" ON)

add_subdirectory(vendor/kissfft)
add_subdirectory(lib)

if(BUILD_CLI)
    add_subdirectory(cli)
endif()

if(BUILD_GUI)
    add_subdirectory(gui)
endif()

if(BUILD_DAEMON)
    add_subdirectory(daemon)
endif()

install(DIRECTORY configs/sensor DESTINATION ${CMAKE_INSTALL_DATADIR}/f87control)
install(FILES udev/99-f87.rules DESTINATION ${CMAKE_INSTALL_LIBDIR}/udev/rules.d)
