cmake_minimum_required(VERSION 3.16)

if (NOT DEFINED CMAKE_TOOLCHAIN_FILE)
    if (DEFINED ENV{VITASDK})
        set(CMAKE_TOOLCHAIN_FILE "$ENV{VITASDK}/share/vita.toolchain.cmake")
    else()
        message(FATAL_ERROR "Please define VITASDK to point to your SDK path!")
    endif()
endif()

project(dave_gnukem_vita)
include("${VITASDK}/share/vita.cmake")

find_package(SDL2 REQUIRED)
find_package(SDL2_mixer REQUIRED)

set(VITA_APP_NAME "Dave Gnukem")
set(VITA_TITLEID "DG0000001")
set(VITA_VERSION "00.01")

set(CMAKE_CXX_STANDARD 14)

add_executable(${PROJECT_NAME}
    src/block.cpp
    src/bullet.cpp
    src/console.cpp
    src/credits.cpp
    src/datadir.cpp
    src/djfile.cpp
    src/djfonts.cpp
    src/djimageload.cpp
    src/djimage.cpp
    src/djlang.cpp
    src/djlog.cpp
    src/djsprite.cpp
    src/djstring.cpp
    src/djtypes.cpp
    src/djutf8.cpp
    src/ed_common.cpp
    src/ed_DrawBoxContents.cpp
    src/ed_lvled.cpp
    src/ed_macros.cpp
    src/ed.cpp
    src/ed_spred.cpp
    src/effect_viewportshadow.cpp
    src/gameending.cpp
    src/game.cpp
    src/graph.cpp
    src/hero.cpp
    src/hiscores.cpp
    src/instructions.cpp
    src/inventory.cpp
    src/keys.cpp
    src/level.cpp
    src/loadedlevel.cpp
    src/localization/djgettext.cpp
    src/mainmenu.cpp
    src/main.cpp
    src/menu.cpp
    src/mission.cpp
    src/mixins.cpp
    src/m_misc.cpp
    src/sdl/djgraph.cpp
    src/sdl/djinput.cpp
    src/sdl/djsound.cpp
    src/sdl/djtime.cpp
    src/settings.cpp
    src/sys_error.cpp
    src/sys_log.cpp
    src/thing_monsters.cpp
    src/thing.cpp
)

target_link_libraries(${PROJECT_NAME}
    SDL2_mixer::SDL2_mixer-static
    SDL2::SDL2
)

target_compile_definitions(${PROJECT_NAME} PRIVATE DATA_DIR="app0:/data")

file(COPY "${CMAKE_CURRENT_SOURCE_DIR}/data" DESTINATION "${CMAKE_CURRENT_BINARY_DIR}" PATTERN ".*" EXCLUDE)

vita_create_self(${PROJECT_NAME}.self ${PROJECT_NAME})
vita_create_vpk(${PROJECT_NAME}.vpk ${VITA_TITLEID} ${PROJECT_NAME}.self
    VERSION ${VITA_VERSION}
    NAME ${VITA_APP_NAME}
    FILE "${CMAKE_CURRENT_BINARY_DIR}/data" "data"
)