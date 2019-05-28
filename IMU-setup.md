Follow this guide

[IMU guide](https://gitlab.com/Nikolajbeast/gorobots/tree/master/examples/sensors/IMU)


when starting your project include the following in your .pro file

    TEMPLATE = app
    CONFIG += console c++11
    CONFIG -= app_bundle
    CONFIG -= qt
    
    SOURCES += main.cpp \
    
    
    
    LIBS += -lboost_thread
    LIBS += -lboost_system
    LIBS += -lconfig++
    LIBS += -lftd2xx
    HEADERS += \