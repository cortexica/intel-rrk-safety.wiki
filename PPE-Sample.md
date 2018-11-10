### Introduction
This sample C++ application demonstrates how to send queries to and receive results from the [PPE service](https://github.com/cortexica/intel-rrk-safety/wiki/PPE-Service) via the REST API using Poco library. The application also demonstrates how to process and visualise the results using OpenCV. 

### Dependencies
* Poco
* OpenCV

### Compilation
To compile the application run the following commands:
```shell
$ cd /home/upsquared/cortexica/sample/
$ mkdir build
$ cd build
$ source /opt/intel/computer_vision_sdk/bin/setupvars.sh
$ cmake ..
$ make
```

### Usage
To start the demo application run the following command:
```shell
$ bin/sample
```
Here is an example of sample application front-end showing the detection results plotted as bounding boxes. The four sliders at the top are used to adjust the sensitivity of the models or to turn them off completely.

<figure>
<img src="https://github.com/cortexica/intel-rrk-safety/blob/master/whitepaper/images/sample.png"/> 
</figure>

### Source code
The application source code is located [here](https://github.com/cortexica/intel-rrk-safety/tree/master/sample) and also on your RRK under */home/upsquared/cortexica/sample/*.

The project files are structured as follows:

```
├── CMakeLists.txt
├── cmake
│   └── FindPoco.cmake
├── include
│   ├── json.h
│   └── ppe.h
└── src
    ├── json.cpp
    ├── main.cpp
    └── ppe.cpp
```

The main functions are implemented in [ppe.cpp](https://github.com/cortexica/intel-rrk-safety/blob/master/sample/src/ppe.cpp) and below is a detailed walk-through.

Include all the required headers:

```C++
#include <Poco/StreamCopier.h>
#include <Poco/Net/MultipartWriter.h>
#include <Poco/Net/HTTPServerResponse.h>
#include <Poco/Util/ServerApplication.h>
#include <Poco/Net/HTTPServerRequest.h>
#include <Poco/Net/HTTPClientSession.h>
#include <Poco/Net/MultipartReader.h>
#include <Poco/URI.h>
#include <iostream>
#include <opencv2/highgui.hpp>

#include "json.h"
#include "ppe.h"
```

Use the required namespaces:

```C++
using namespace cv;
using namespace std;
using namespace Poco;
using namespace Poco::Net;
using namespace Poco::Util;
```

Initialise the static member variables used by the OpenCV track bar call-back function *onTrackbar()* to modify model thresholds. If a threshold is set to zero the model is disabled.

```C++
int PPE::m_ppeThreshold       = 50;
int PPE::m_personThreshold    = 50;
int PPE::m_bodyPartsThreshold = 50;
int PPE::m_faceThreshold      = 50;
```

Constructor where we initialise OpenCV window and the track bars.

```C++
PPE::PPE() : m_windowName("Cortexica PPE sample")
{
    namedWindow(m_windowName, WINDOW_NORMAL);
    resizeWindow(m_windowName, 1920, 1080);
    setWindowProperty(m_windowName, CV_WND_PROP_FULLSCREEN, CV_WINDOW_FULLSCREEN);

    createTrackbar("PPE detection threshold", m_windowName, &m_ppeThreshold, 100, onTrackbar);
    createTrackbar("Person detection threshold", m_windowName, &m_personThreshold, 100, onTrackbar);
    createTrackbar("Body parts detectiwon threshold", m_windowName, &m_bodyPartsThreshold, 100, onTrackbar);
    createTrackbar("Face detection threshold", m_windowName, &m_faceThreshold, 100, onTrackbar);
}
```

The initial part of the *run()* method that implements the main loop. The code below opens the camera with desired parameters.

```C++
int PPE::run() const
{
    VideoCapture capture(0);
    capture.set(CAP_PROP_FRAME_WIDTH, 1280);
    capture.set(CAP_PROP_FRAME_HEIGHT, 720);
    capture.set(CV_CAP_PROP_FOURCC, CV_FOURCC('M', 'J', 'P', 'G'));

    if (!capture.isOpened())
    {
        cerr << "Error: Could not initialise camera" << endl;
        return EXIT_FAILURE;
    }
```

The main loop where we obtain an image from the camera and then draw some text with basic instructions on how to control the application.

```C++
    bool continuousPPEInProgress = true;

    while (true)
    {
        Mat frame;
        capture.read(frame);
        putText(frame, "esc - exit", Point(0, 10), 1, 1, Scalar(255, 0, 0));
        putText(frame, "space - single query", Point(0, 25), 1, 1, Scalar(255, 0, 0));
        putText(frame, "c - continuous queries", Point(0, 40), 1, 1, Scalar(255, 0, 0));
```
If continuous monitoring is enabled we need to check for the status value of *50100* signifying that the time limit has been reached. If the continuous monitoring is disabled then we simply draw the image with the text.

```C++
        if (continuousPPEInProgress)
        {
            const Json::Value results = sendRequest(frame, true);
            const int         status  = results["status"].asInt();

            // The time limit for the continuous mode has been reached
            if (status == 50100)
            {
                continuousPPEInProgress = false;
                continue;
            }

            drawResults(results, frame);
        }
        else
        {
            imshow(m_windowName, frame);
        }
```

This is the final part of the loop where we check for specific key presses. If the *space bar* was pressed then we send a single request to the PPE Service REST API and receive the results, which are then passed to the *drawResults()* for visualisation. The visualised results will remain shown on the screen until you press any key. This is done using the *waitKey(0)* method. Pressing *'c'* key will enable continuous mode and pressing *'Esc'* will terminate the application.

```C++
        const char key = static_cast<char>(waitKey(1));
        if (key == ' ' && !continuousPPEInProgress)
        {
            const Json::Value results = sendRequest(frame, false);
            drawResults(results, frame);
            waitKey(0);
        }
        else if (key == 'c')
        {
            continuousPPEInProgress = true;
        }
        else if (key == 27) // ESC
        {
            break;
        }
    }

    return EXIT_SUCCESS;
}
```
