# File: UI/CMakeLists.txt
# File: UI/CMakeLists.txt

qt_add_executable(Logisimp
    MANUAL_FINALIZATION
    main.cpp
    mainwindow.cpp mainwindow.h mainwindow.ui
    canvas.cpp canvas.h
    circuit.cpp circuit.h
    gate.cpp gate.h
    gates.h
    port.cpp port.h
    wire.cpp wire.h
    spritesheet.cpp spritesheet.h
    circuitcontroller.cpp circuitcontroller.h
    camera.cpp camera.h
    projectserializer.cpp projectserializer.h
    customgate.cpp customgate.h
    # app_resources.qrc   <- add your .qrc file here (path relative to UI/)
)

target_link_libraries(Logisimp PRIVATE
    Qt6::Widgets
    Qt6::OpenGLWidgets
    logic_engine
)

set_target_properties(Logisimp PROPERTIES
    MACOSX_BUNDLE TRUE
    WIN32_EXECUTABLE TRUE
)

qt_finalize_executable(Logisimp)
