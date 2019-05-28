# Linux - OpenCV & qtcreator installation
This guide assumes that you are running Ubuntu 18.

Run the following command in your terminal:
`sudo apt install libopencv-dev qtcreator qt5-qmake`
After it is done installing, open a new terminal and type:
`qtcreator`
Make a new solution with the desired files.
Type the following in the .pro file 

    CONFIG += console c++11
    CONFIG -= app_bundle
    
    
    DEFINES += QT_DEPRECATED_WARNINGS
    
    CONFIG += link_pkgconfig
    PKGCONFIG += opencv
    
    
    SOURCES += main.cpp \
    
    
    
(update to your own paths) 
   
    win32:CONFIG(release, debug|release): LIBS += -L$$PWD/../../../../usr/lib/x86_64-linux-gnu/release/ -lrealsense2
    else:win32:CONFIG(debug, debug|release): LIBS += -L$$PWD/../../../../usr/lib/x86_64-linux-gnu/debug/ -lrealsense2
    else:unix: LIBS += -L$$PWD/../../../../usr/lib/x86_64-linux-gnu/ -lrealsense2
    
    INCLUDEPATH += $$PWD/../../../../usr/lib/x86_64-linux-gnu
    DEPENDPATH += $$PWD/../../../../usr/lib/x86_64-linux-gnu
    
    HEADERS += \


now you can include openCV in source.cpp file

    #include<opencv2/opencv.hpp>


# Windows 10 - OpenCV installation

Download:
[OpenCV ](https://github.com/opencv/opencv.git)


After downloading this navigate to (advanced systemsettings)

Click on envrionment variable:

In the systemvariable box, find Path -> edit -> new. Add "D:\Programmer\opencv\build\x64\vc14\bin" or whatever your complete path is to the opencv bin file. 

Open a new Visual studio project and add a source.cpp file to start your work, paste in the following: 



    #include<iostream>
    #include<opencv2/opencv.hpp>
    #include<opencv2/highgui.hpp>
    #include <opencv2/core/core.hpp>
    
    
    using namespace std;
    using namespace cv;
    int main()
    {
    Mat3b img = imread("lena.jpg"); 

Remember to download an image yourself and if you dont give a path to the image, the image must be in project folder. 
 
    if (!img.data)
    {
    std::cout << "Image not loaded \n";
    return -1;
    }
    namedWindow("img", WINDOW_NORMAL);
    imshow("img", img);
    waitKey(0);
    
    return 0;
    }


Right now it should give some errors because we still need to link visual studio to the different needed libaries and directories of opencv

Now right click on the project and naviate to properties. 
Set Configuration to All Configurations & set Platform to All Platforms. 

Then find C/C++ -> General -> Additional Include Directories: add "D:\Programmer\opencv\build\include" (Your path to opencv include)
Under Linker -> General -> Additional Library Dependencies: add "D:\Programmer\opencv\build\x64\vc14\lib" (Your path to opencv lib)
And under Linker -> Input -> Additional Dependencies: add "opencv_world401d.lib" (This file should be located in your opencv lib file, you might have two but only add the d.lib file)


Build the program and it should display an image of lena or whatever picture you have selected. 

This way of adding libs and dependencies is the same for realsense.

GL & HF
TOB Robotics.
