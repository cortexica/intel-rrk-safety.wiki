### Introduction
This sample C++ application demonstrates how to send queries to and receive results from the [PPE service](https://github.com/cortexica/intel-rrk-safety/wiki/PPE-Service) via the REST API using Poco library. The application also demonstrates how to process and visualise the results using OpenCV. 

### Dependencies
* Poco
* OpenCV

### Compilation
To compile the application run the following commands:
```shell
$ cd /home/upsquared/cortexica/samples/c++/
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
The application source code is located [here](https://github.com/cortexica/intel-rrk-safety/tree/master/samples/c++) and also on your RRK under */home/upsquared/cortexica/samples/c++/*.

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

Here is the method used for sending the image and the JSON parameters to the PPE Service REST API. This method takes two parameters. The *frame* is the image obtained from the camera. The *continuous* boolean specifies whether the request is for the continuous mode or for a single image mode. This boolean is used to set the correct endpoint. 

This RRK runs everything locally and therefore we set the *host* string parameter to "localhost". You can send request from another network location but then you would change the "localhost" for the IP address where the PPE Service is running.

The POST requests sent to the PPE Service need to be in multipart/form-data format and must contain an image and a JSON specifying the options. Firstly, we encode the image and create a data stream. Secondly, we create the JSON object based on the current threshold values. After this, we send the image and the JSON to the target host and port and wait for the results.
 
```C++
Json::Value PPE::sendRequest(const Mat& frame, const bool continuous) const
{
    const string       endpoint = continuous ? "/continuous-ppe" : "/ppe";
    const string       host     = "localhost";
    const Poco::UInt16 port     = 8081;
    HTTPClientSession  session(host, port);
    HTTPRequest        request(HTTPRequest::HTTP_POST, endpoint, HTTPMessage::HTTP_1_1);

    request.setKeepAlive(true);
    const string boundary = MultipartWriter::createBoundary();
    request.setContentType("multipart/form-data; boundary=" + boundary);
    request.setChunkedTransferEncoding(false);

    stringstream    body;
    MultipartWriter multipartWriter(body, boundary);

    MessageHeader messageHeader;
    const string  dispJson("form-data; name=\"options\"");
    messageHeader.set("Content-Disposition", dispJson);
    multipartWriter.nextPart(messageHeader);

    vector<uchar> imageData;
    imencode(".jpg", frame, imageData);
    stringstream dataStream;
    dataStream.write(reinterpret_cast<const char*>(imageData.data()), imageData.size());

    Json::Value jsonHeader;
    jsonHeader["detectPPE"]          = m_ppeThreshold > 0 ? true : false;
    jsonHeader["detectPersons"]      = m_personThreshold > 0 ? true : false;
    jsonHeader["detectBodyParts"]    = m_bodyPartsThreshold > 0 ? true : false;
    jsonHeader["detectFaces"]        = m_faceThreshold > 0 ? true : false;
    jsonHeader["ppeThreshold"]       = m_ppeThreshold / 100.0f;
    jsonHeader["personThreshold"]    = m_personThreshold / 100.0f;
    jsonHeader["bodyPartsThreshold"] = m_bodyPartsThreshold / 100.0f;
    jsonHeader["faceThreshold"]      = m_faceThreshold / 100.0f;

    Json::FastWriter fastwriter;
    body << fastwriter.write(jsonHeader);

    dataStream.rdbuf()->pubseekpos(0);
    if (dataStream.rdbuf()->in_avail() > 0)
    {
        messageHeader.clear();
        const string dispData("form-data; name=\"image\"");
        messageHeader.set("Content-Disposition", dispData);
        multipartWriter.nextPart(messageHeader);
        body << dataStream.rdbuf();
    }

    multipartWriter.close();

    const unsigned int contentLength = body.str().size();
    request.setContentLength(contentLength);

    ostream& requestStream = session.sendRequest(request); // Send request header
    requestStream << body.rdbuf();                         // Send request body
    requestStream.flush();

    Poco::Net::HTTPResponse res;
    stringstream            resultsStream;
    std::istream&           is = session.receiveResponse(res);
    Json::Reader            reader;
    Json::Value             results;
    Poco::StreamCopier::copyStream(is, resultsStream);

    if (!reader.parse(resultsStream.str(), results))
    {
        cerr << reader.getFormattedErrorMessages();
    }
    else
    {
        cout << "Received results: " << results.toStyledString() << endl;
    }

    return results;
}
```

Here is the method that is used for visualisation of the results. This method extracts all the information from the results JSON and does some basic logic to determine if a person is wearing PPE or not. If a person is wearing the PPE then the bounding boxes will be green. If a person is not wearing all the required PPE then the bounding boxes will be red. In this simple example the detected face bounding box is extended vertically such that we can check for intersections with the PPE bounding boxes. The PPE check is satisfied only if a face bounding box intersects with both a helmet and a vest bounding boxes.

```C++
void PPE::drawResults(const Json::Value& results, Mat& frame) const
{
    vector<Rect>      ppe;
    vector<Rect>      persons[2];
    vector<Rect>      objects;
    vector<string>    categoryClasses;
    vector<float>     confidenceLevels;
    const Json::Value classifications = results["result"];
    bool              helmetFound     = false;
    bool              vestFound       = false;

    for (size_t i = 0; i < classifications.size(); i++)
    {
        const Json::Value  values        = classifications.get(i, Json::Value());
        const string       categoryClass = values.get("categoryClass", Json::Value()).asString();
        const float        confidence    = values.get("confidence", Json::Value()).asFloat();
        const float        xStart        = values.get("xStart", Json::Value()).asFloat();
        const float        xEnd          = values.get("xEnd", Json::Value()).asFloat();
        const float        yStart        = values.get("yStart", Json::Value()).asFloat();
        const float        yEnd          = values.get("yEnd", Json::Value()).asFloat();
        const unsigned int width         = static_cast<unsigned int>(frame.cols);
        const unsigned int height        = static_cast<unsigned int>(frame.rows);

        categoryClasses.push_back(categoryClass);
        confidenceLevels.push_back(confidence);
        const Rect rect(Point(xStart * width, yStart * height), Point(xEnd * width, yEnd * height));

        if (categoryClass == "helmet")
        {
            helmetFound = true;
            ppe.push_back(rect);
        }
        else if (categoryClass == "vest")
        {
            vestFound = true;
            ppe.push_back(rect);
        }
        else if (categoryClass == "face")
        {
            Rect expandedRect = rect;
            expandedRect += Size(0, frame.rows - rect.height);
            expandedRect -= Point(0, rect.y);
            persons[0].push_back(rect);
            persons[1].push_back(expandedRect);
        }

        objects.push_back(rect);
    }

    const bool         ppeFound           = helmetFound && vestFound;
    const double       fontScale          = 1.15;
    const int          verticalTextOffset = 8;
    const unsigned int thickness          = 1;
    const unsigned int fontFace           = 1;

    // Draw all boxes in white
    for (size_t i = 0; i < objects.size(); i++)
    {
        rectangle(frame, objects.at(i), Scalar::all(255), thickness, cv::LINE_AA);
        Point textPosition(objects.at(i).x, objects.at(i).y - verticalTextOffset);
        putText(frame, to_string(confidenceLevels.at(i)), textPosition, fontFace, fontScale, Scalar::all(255));
        textPosition.y -= verticalTextOffset * 2;
        putText(frame, categoryClasses.at(i), textPosition, fontFace, fontScale, Scalar::all(255));
    }

    // Draw PPE and person boxes in red or green depending on whether required PPE was found or not
    for (size_t i = 0; i < persons[1].size(); i++)
    {
        Scalar colour = Scalar(0, 0, 255);
        for (size_t j = 0; j < ppe.size(); j++)
        {
            const bool intersects = ((persons[1].at(i) & ppe.at(j)).area() > 0);
            if (intersects)
            {
                colour = ppeFound ? Scalar(0, 255, 0) : Scalar(0, 0, 255);
                rectangle(frame, ppe.at(j), colour, thickness + 2, cv::LINE_AA);
                ppe.erase(ppe.begin(), ppe.begin() + j);
            }
        }
        rectangle(frame, persons[0].at(i), colour, thickness + 2, cv::LINE_AA);
    }

    imshow(m_windowName, frame);
}
```



