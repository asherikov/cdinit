cmake_minimum_required(VERSION 3.10.0)
project(cdinit LANGUAGES CXX VERSION 0.4.0)

# dinit is C++11 code and relies on std::allocator<T>::construct, which is
# removed in C++20 mode, pin C++17
# https://github.com/davmac314/dinit/issues/579
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

#########################
# configuration

set(DINIT_CONFIG_DIR "${CMAKE_BINARY_DIR}/buildconfig/includes/")
file(MAKE_DIRECTORY "${DINIT_CONFIG_DIR}")

set(DINIT_CONFIG_HEADER "${DINIT_CONFIG_DIR}/mconfig.h")
set(DINIT_SBINDIR "/sbin")
set(DINIT_SYSCONTROLSOCKET "") # should be specified in command line
set(DINIT_VERSION "0.19.4")

file(WRITE "${DINIT_CONFIG_HEADER}"
"#ifndef DINIT_MCONFIG_H\n\
#define DINIT_MCONFIG_H 1\n\
\n\
#define DEFAULT_AUTO_RESTART NEVER\n\
#define USE_INITGROUPS 1\n\
\n\
constexpr static char DINIT_VERSION[] = \"${DINIT_VERSION}\";\n\
constexpr static char SYSCONTROLSOCKET[] = \"${DINIT_SYSCONTROLSOCKET}\";\n\
constexpr static char BINDIR[] = \"/usr/local/bin\";\n\
constexpr static char SBINDIR[] = \"${DINIT_SBINDIR}\";\n\
constexpr static char SHUTDOWN_PREFIX[] = \"\";\n\
constexpr static unsigned DEFAULT_START_TIMEOUT = 60;\n\
constexpr static unsigned DEFAULT_STOP_TIMEOUT = 10;\n\
\n\
#endif\n"
)
#########################


#########################
# executables
include_directories(
    dinit/src/includes
    dinit/dasynq/include/
    ${DINIT_CONFIG_DIR}
)


add_executable(cdinitctl
    dinit/src/dinitctl.cc
    dinit/src/dinit-client.cc
    dinit/src/dinit-iostream.cc
    dinit/src/options-processing.cc
    dinit/src/settings.cc
)

add_executable(cdinitcheck
    dinit/src/dinit-check.cc
    dinit/src/dinit-client.cc
    dinit/src/dinit-iostream.cc
    dinit/src/options-processing.cc
    dinit/src/settings.cc
)

add_executable(cdinitmonitor
    dinit/src/dinit-monitor.cc
)

add_executable(cdinit
    dinit/src/dinit.cc
    dinit/src/dinit-client.cc
    dinit/src/dinit-iostream.cc
    dinit/src/load-service.cc
    dinit/src/service.cc
    dinit/src/proc-service.cc
    dinit/src/baseproc-service.cc
    dinit/src/control.cc
    dinit/src/dinit-log.cc
    dinit/src/dinit-main.cc
    dinit/src/run-child-proc.cc
    dinit/src/options-processing.cc
    dinit/src/dinit-env.cc
    dinit/src/settings.cc
)
#########################



#############
## Install ##
#############

install(TARGETS cdinit cdinitctl cdinitcheck cdinitmonitor
    ARCHIVE DESTINATION lib
    LIBRARY DESTINATION lib
    RUNTIME DESTINATION bin
)

#############
## Install Scripts and Services ##
#############

install(PROGRAMS
    scripts/cdinit.sh
    DESTINATION bin
)

foreach(DIR cdinit)
    install(DIRECTORY ${DIR}
        DESTINATION share/${PROJECT_NAME}/
        USE_SOURCE_PERMISSIONS
    )
endforeach()
