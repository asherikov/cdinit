cmake_minimum_required(VERSION 3.10.0)
project(cdinit_ros2 LANGUAGES NONE VERSION 0.4.0)

#############
## Install ##
#############

foreach(DIR cdinit config)
    install(DIRECTORY ${DIR}
        DESTINATION share/${PROJECT_NAME}/
        USE_SOURCE_PERMISSIONS
    )
endforeach()
