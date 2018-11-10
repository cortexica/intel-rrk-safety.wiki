The PPE service is a C++ application running a HTTP server with a REST API. This service is able to run inference on multiple deep learning models in parallel on all the available CPU, GPU and VPU processors to obtain the results in the shortest time possible. The service starts automatically running after the operating system is initialised and then continues running on the port 8081. The REST API has the following endpoints that can be used to interact with the service:

* **/ppe** – single image mode allowing maximum of 10 requests followed by 180 seconds timeout
* **/continuous-ppe** – continuous mode allowing unlimited number of images within 20 seconds followed by 180 seconds timeout

Both endpoints accept multipart/form-data POST requests containing an image and a JSON specifying the query options. For example the following JSON options example enables all the four models with thresholds set to 60% confidence. The threshold parameters are optional and if no threshold is set then the default value of 50% confidence will be applied.

```javascript
{
“detectPPE”: true,
“detectFaces”: true,
“detectPersons”: true,
“detectBodyParts”: true,
“ppeThreshold”: 0.6,
“faceThreshold”: 0.6,
“personThreshold”: 0.6,
“bodyPartsThreshold”: 0.6
}
```

Since the PPE service provides the REST interface the integration with your own application is very easy and can be also done accross the network. The sample application described in the next section shows how to achieve this integration using C++ but you can use any programming language or method. For example, here is a curl request code:

```shell
curl
−−request POST
−−url http://localhost:8081/ppe
−−header ’content−type:multipart/form−data; boundary=−−−−WebKitFormBoundary’
−−form’ options={
“detectPPE “ : true,
“detectFaces “ : true,
“detectPersons “ : true,
“detectBodyParts “ : true,
“ppeThreshold “ : 0.6,
“faceThreshold “ : 0.6,
“personThreshold “ : 0.6,
“bodyPartsThreshold “ : 0.6}’
−−form image=@example.png
```

The following snipped shows a JSON results example:

```javascript
{
  "ms": 49,
  "result": [
    {
      "categoryClass": "vest",
      "confidence": 0.92055,
      "xEnd": 0.82968,
      "xStart": 0.4789,
      "yEnd": 0.99027,
      "yStart": 0.36382
    },
    {
      "categoryClass": "helmet",
      "confidence": 0.95361,
      "xEnd": 0.74687,
      "xStart": 0.58749,
      "yEnd": 0.21527,
      "yStart": 0.03449
    },
    {
      "categoryClass": "face",
      "confidence": 1,
      "xEnd": 0.92653,
      "xStart": 0.61093,
      "yEnd": 0.41527,
      "yStart": 0.13194
    }
  ],
  "status": 0
}
```

where **ms** is inference time in milliseconds, **categoryClass** is the class of the detected object, confidence is the detection confidence level (e.g. 0.95 =95% confidence) and **xStart**, **xEnd**, **yStart**, **yEnd** define the bounding boxes of the detected object. When multiplied with the image dimensions, pixel coordinates can be obtained. For example, a bounding box in OpenCV can be created using:

```
cv::Rect rect(cv::Point(xStart * width, yStart * height), cv::Point(xEnd * width, yEnd * height))