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
    └── [ppe.cpp](https://github.com/cortexica/intel-rrk-safety/blob/master/sample/src/ppe.cpp)
```

All the relevant source code is located in the [ppe.cpp](https://github.com/cortexica/intel-rrk-safety/blob/master/sample/src/ppe.cpp) and below is a detailed walk-through of this source file.
