cmake_minimum_required(VERSION 3.16)
include("$ENV{VITASDK}/share/vita.cmake" REQUIRED)
project(mushihime C)

set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -O2 -std=gnu17 -mthumb -ffixed-r9 -Wall -Wno-unused-function -Wno-misleading-indentation")

add_executable(mushihime
  src/main.c src/loader.c src/imports.c src/log.c src/debugScreen.c src/objc.c
  src/foundation.c src/collections.c src/uikit.c src/gl.c src/threads.c
  src/files.c src/audio.c src/md5.c src/misc.c src/cg.c src/input.c
  src/archive.c src/font.c src/storekit.c src/convert.c src/mushi.c
  src/pad.c src/overlay.c src/music.c)
target_link_libraries(mushihime
  vitaGL vitashark SceShaccCgExt mathneon taihen_stub SceShaccCg_stub
  SceKernelDmacMgr_stub SceGxm_stub SceAppMgr_stub SceCommonDialog_stub
  SceSysmodule_stub stdc++ kubridge_stub SceCtrl_stub SceDisplay_stub
  SceSysmem_stub SceIofilemgr_stub SceAudio_stub SceAudiodec_stub
  SceTouch_stub ScePower_stub pthread m)

vita_create_self(eboot.bin mushihime UNSAFE)
vita_create_vpk(Mushihimesama.vpk BUGP00001 eboot.bin VERSION 01.10 NAME "Mushihimesama"
  FILE sce_sys/icon0.png sce_sys/icon0.png
  FILE sce_sys/pic0.png sce_sys/pic0.png
  FILE sce_sys/livearea/contents/bg.png sce_sys/livearea/contents/bg.png
  FILE sce_sys/livearea/contents/startup.png sce_sys/livearea/contents/startup.png
  FILE sce_sys/livearea/contents/template.xml sce_sys/livearea/contents/template.xml
  FILE sce_sys/manual/001.png sce_sys/manual/001.png
  FILE sce_sys/manual/002.png sce_sys/manual/002.png
  FILE sce_sys/manual/003.png sce_sys/manual/003.png
  FILE sce_sys/manual/004.png sce_sys/manual/004.png
  FILE sce_sys/manual/005.png sce_sys/manual/005.png
  FILE sce_sys/manual/006.png sce_sys/manual/006.png
  FILE sce_sys/manual/007.png sce_sys/manual/007.png
  FILE sce_sys/manual/008.png sce_sys/manual/008.png
  FILE sce_sys/manual/009.png sce_sys/manual/009.png
  FILE res/LiberationSans-Bold.ttf res/LiberationSans-Bold.ttf
  FILE res/ipag.ttf res/ipag.ttf
  FILE res/LICENSE-Liberation.txt res/LICENSE-Liberation.txt
  FILE res/LICENSE-IPAfont.txt res/LICENSE-IPAfont.txt
  FILE bezels/bezel1.png bezels/bezel1.png
  FILE bezels/bezel2.png bezels/bezel2.png
  FILE bezels/bezel3.png bezels/bezel3.png
  FILE bezels/bezel4.png bezels/bezel4.png
  FILE bezels/bezel5.png bezels/bezel5.png
  FILE bezels/bezel6.png bezels/bezel6.png
  FILE bezels/bezel7.png bezels/bezel7.png
  FILE bezels/bezel_menu.png bezels/bezel_menu.png
  FILE bezels/bezel_vertical.png bezels/bezel_vertical.png
  FILE bezels/hs/type_m.png bezels/hs/type_m.png
  FILE bezels/hs/type_w.png bezels/hs/type_w.png
  FILE bezels/hs/type_s.png bezels/hs/type_s.png
  FILE bezels/hs/stage.png bezels/hs/stage.png
  FILE bezels/hs/boss1.png bezels/hs/boss1.png
  FILE bezels/hs/boss2.png bezels/hs/boss2.png
  FILE bezels/hs/boss3.png bezels/hs/boss3.png
  FILE bezels/hs/boss4.png bezels/hs/boss4.png
  FILE bezels/hs/boss5.png bezels/hs/boss5.png
  FILE bezels/hs/boss5_2.png bezels/hs/boss5_2.png
  FILE bezels/hs/clear_original.png bezels/hs/clear_original.png
  FILE bezels/hs/clear_maniac.png bezels/hs/clear_maniac.png
  FILE bezels/hs/clear_ultra.png bezels/hs/clear_ultra.png)
