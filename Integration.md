### C++ (Poco)
[See PPE Sample section](https://github.com/cortexica/intel-rrk-safety/wiki/PPE-Sample)

### C (LibCurl)
```c
CURL *hnd = curl_easy_init();

curl_easy_setopt(hnd, CURLOPT_CUSTOMREQUEST, "POST");
curl_easy_setopt(hnd, CURLOPT_URL, "http://127.0.0.1:8081/ppe");

struct curl_slist *headers = NULL;
headers = curl_slist_append(headers, "postman-token: 5c7db884-1f41-63ec-e634-292f514392a2");
headers = curl_slist_append(headers, "cache-control: no-cache");
headers = curl_slist_append(headers, "content-type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW");
curl_easy_setopt(hnd, CURLOPT_HTTPHEADER, headers);

curl_easy_setopt(hnd, CURLOPT_POSTFIELDS, "------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"options\"\r\n\r\n{\n  \"detectPPE\": true,\n  \"detectFaces\": true,\n  \"detectPersons\": true,\n  \"detectBodyParts\": true,\n  \"ppeThreshold\": 0.5,\n  \"faceThreshold\": 0.5,\n  \"personThreshold\": 0.5,\n  \"bodyPartsThreshold\": 0.5\n}\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"image\"; filename=\"example.jpg\"\r\nContent-Type: image/jpeg\r\n\r\n\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW--");

CURLcode ret = curl_easy_perform(hnd);
```


### Python (http.client Python 3)
```pyhon
import http.client

conn = http.client.HTTPConnection("127.0.0.1:8081")

payload = "------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"options\"\r\n\r\n{\n  \"detectPPE\": true,\n  \"detectFaces\": true,\n  \"detectPersons\": true,\n  \"detectBodyParts\": true,\n  \"ppeThreshold\": 0.5,\n  \"faceThreshold\": 0.5,\n  \"personThreshold\": 0.5,\n  \"bodyPartsThreshold\": 0.5\n}\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"image\"; filename=\"example.jpg\"\r\nContent-Type: image/jpeg\r\n\r\n\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW--"

headers = {
    'content-type': "multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW",
    'cache-control': "no-cache",
    'postman-token': "ff97c76f-e47e-ae5b-6da2-6afea2e67afd"
    }

conn.request("POST", "/ppe", payload, headers)

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8"))
```

### Python (Requests)
```pyhon
import requests

url = "http://127.0.0.1:8081/ppe"

payload = "------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"options\"\r\n\r\n{\n  \"detectPPE\": true,\n  \"detectFaces\": true,\n  \"detectPersons\": true,\n  \"detectBodyParts\": true,\n  \"ppeThreshold\": 0.5,\n  \"faceThreshold\": 0.5,\n  \"personThreshold\": 0.5,\n  \"bodyPartsThreshold\": 0.5\n}\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"image\"; filename=\"example.jpg\"\r\nContent-Type: image/jpeg\r\n\r\n\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW--"
headers = {
    'content-type': "multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW",
    'cache-control': "no-cache",
    'postman-token': "1154bdc5-711d-f614-9ad4-68383e3169f0"
    }

response = requests.request("POST", url, data=payload, headers=headers)

print(response.text)
```

### C# (RestSharp)
```C#
var client = new RestClient("http://127.0.0.1:8081/ppe");
var request = new RestRequest(Method.POST);
request.AddHeader("postman-token", "3a44cdf6-9127-9f23-f749-b930af3ad9e0");
request.AddHeader("cache-control", "no-cache");
request.AddHeader("content-type", "multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW");
request.AddParameter("multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW", "------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"options\"\r\n\r\n{\n  \"detectPPE\": true,\n  \"detectFaces\": true,\n  \"detectPersons\": true,\n  \"detectBodyParts\": true,\n  \"ppeThreshold\": 0.5,\n  \"faceThreshold\": 0.5,\n  \"personThreshold\": 0.5,\n  \"bodyPartsThreshold\": 0.5\n}\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"image\"; filename=\"example.jpg\"\r\nContent-Type: image/jpeg\r\n\r\n\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW--", ParameterType.RequestBody);
IRestResponse response = client.Execute(request);
```

### Java (OK HTTP)
```java
OkHttpClient client = new OkHttpClient();

MediaType mediaType = MediaType.parse("multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW");
RequestBody body = RequestBody.create(mediaType, "------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"options\"\r\n\r\n{\n  \"detectPPE\": true,\n  \"detectFaces\": true,\n  \"detectPersons\": true,\n  \"detectBodyParts\": true,\n  \"ppeThreshold\": 0.5,\n  \"faceThreshold\": 0.5,\n  \"personThreshold\": 0.5,\n  \"bodyPartsThreshold\": 0.5\n}\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"image\"; filename=\"example.jpg\"\r\nContent-Type: image/jpeg\r\n\r\n\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW--");
Request request = new Request.Builder()
  .url("http://127.0.0.1:8081/ppe")
  .post(body)
  .addHeader("content-type", "multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW")
  .addHeader("cache-control", "no-cache")
  .addHeader("postman-token", "aa8dfcca-51b9-cd19-aec6-1a23675d7a53")
  .build();

Response response = client.newCall(request).execute();
```

### Java (Unirest)
```java
HttpResponse<String> response = Unirest.post("http://127.0.0.1:8081/ppe")
  .header("content-type", "multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW")
  .header("cache-control", "no-cache")
  .header("postman-token", "f47d6993-8693-660b-114c-88b0b1c06767")
  .body("------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"options\"\r\n\r\n{\n  \"detectPPE\": true,\n  \"detectFaces\": true,\n  \"detectPersons\": true,\n  \"detectBodyParts\": true,\n  \"ppeThreshold\": 0.5,\n  \"faceThreshold\": 0.5,\n  \"personThreshold\": 0.5,\n  \"bodyPartsThreshold\": 0.5\n}\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"image\"; filename=\"example.jpg\"\r\nContent-Type: image/jpeg\r\n\r\n\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW--")
  .asString();
```



### JavaScript (Jquery AJAX)
```javascript
var form = new FormData();
form.append("options", "{\n  \"detectPPE\": true,\n  \"detectFaces\": true,\n  \"detectPersons\": true,\n  \"detectBodyParts\": true,\n  \"ppeThreshold\": 0.5,\n  \"faceThreshold\": 0.5,\n  \"personThreshold\": 0.5,\n  \"bodyPartsThreshold\": 0.5\n}");
form.append("image", "example.jpg");

var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://127.0.0.1:8081/ppe",
  "method": "POST",
  "headers": {
    "cache-control": "no-cache",
    "postman-token": "68fbd0e9-634d-f267-964e-90ac70f0f075"
  },
  "processData": false,
  "contentType": false,
  "mimeType": "multipart/form-data",
  "data": form
}

$.ajax(settings).done(function (response) {
  console.log(response);
});
```

### JavaScript (Jquery XHR)
```javascript
var data = new FormData();
data.append("options", "{\n  \"detectPPE\": true,\n  \"detectFaces\": true,\n  \"detectPersons\": true,\n  \"detectBodyParts\": true,\n  \"ppeThreshold\": 0.5,\n  \"faceThreshold\": 0.5,\n  \"personThreshold\": 0.5,\n  \"bodyPartsThreshold\": 0.5\n}");
data.append("image", "example.jpg");

var xhr = new XMLHttpRequest();
xhr.withCredentials = true;

xhr.addEventListener("readystatechange", function () {
  if (this.readyState === 4) {
    console.log(this.responseText);
  }
});

xhr.open("POST", "http://127.0.0.1:8081/ppe");
xhr.setRequestHeader("cache-control", "no-cache");
xhr.setRequestHeader("postman-token", "ea36323e-01d7-d8e0-0cfa-bf2ca5ddc41b");

xhr.send(data);
```

### Objective C (NSURL)
```objective-c
#import <Foundation/Foundation.h>

NSDictionary *headers = @{ @"content-type": @"multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW",
                           @"cache-control": @"no-cache",
                           @"postman-token": @"10132d30-8375-8237-4c81-a94683f2bcd0" };
NSArray *parameters = @[ @{ @"name": @"options", @"value": @"{
  \"detectPPE\": true,
  \"detectFaces\": true,
  \"detectPersons\": true,
  \"detectBodyParts\": true,
  \"ppeThreshold\": 0.5,
  \"faceThreshold\": 0.5,
  \"personThreshold\": 0.5,
  \"bodyPartsThreshold\": 0.5
}" },
                         @{ @"name": @"image", @"fileName": @"example.jpg" } ];
NSString *boundary = @"----WebKitFormBoundary7MA4YWxkTrZu0gW";

NSError *error;
NSMutableString *body = [NSMutableString string];
for (NSDictionary *param in parameters) {
    [body appendFormat:@"--%@\r\n", boundary];
    if (param[@"fileName"]) {
        [body appendFormat:@"Content-Disposition:form-data; name=\"%@\"; filename=\"%@\"\r\n", param[@"name"], param[@"fileName"]];
        [body appendFormat:@"Content-Type: %@\r\n\r\n", param[@"contentType"]];
        [body appendFormat:@"%@", [NSString stringWithContentsOfFile:param[@"fileName"] encoding:NSUTF8StringEncoding error:&error]];
        if (error) {
            NSLog(@"%@", error);
        }
    } else {
        [body appendFormat:@"Content-Disposition:form-data; name=\"%@\"\r\n\r\n", param[@"name"]];
        [body appendFormat:@"%@", param[@"value"]];
    }
}
[body appendFormat:@"\r\n--%@--\r\n", boundary];
NSData *postData = [body dataUsingEncoding:NSUTF8StringEncoding];

NSMutableURLRequest *request = [NSMutableURLRequest requestWithURL:[NSURL URLWithString:@"http://127.0.0.1:8081/ppe"]
                                                       cachePolicy:NSURLRequestUseProtocolCachePolicy
                                                   timeoutInterval:10.0];
[request setHTTPMethod:@"POST"];
[request setAllHTTPHeaderFields:headers];
[request setHTTPBody:postData];

NSURLSession *session = [NSURLSession sharedSession];
NSURLSessionDataTask *dataTask = [session dataTaskWithRequest:request
                                            completionHandler:^(NSData *data, NSURLResponse *response, NSError *error) {
                                                if (error) {
                                                    NSLog(@"%@", error);
                                                } else {
                                                    NSHTTPURLResponse *httpResponse = (NSHTTPURLResponse *) response;
                                                    NSLog(@"%@", httpResponse);
                                                }
                                            }];
[dataTask resume];
```

### PHP (HttpRequest)
```php
var http = require("http");

var options = {
  "method": "POST",
  "hostname": "127.0.0.1",
  "port": "8081",
  "path": "/ppe",
  "headers": {
    "content-type": "multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW",
    "cache-control": "no-cache",
    "postman-token": "89848ad7-0df7-3a06-522c-7b46d420a1dc"
  }
};

var req = http.request(options, function (res) {
  var chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function () {
    var body = Buffer.concat(chunks);
    console.log(body.toString());
  });
});

req.write("------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"options\"\r\n\r\n{\n  \"detectPPE\": true,\n  \"detectFaces\": true,\n  \"detectPersons\": true,\n  \"detectBodyParts\": true,\n  \"ppeThreshold\": 0.5,\n  \"faceThreshold\": 0.5,\n  \"personThreshold\": 0.5,\n  \"bodyPartsThreshold\": 0.5\n}\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"image\"; filename=\"example.jpg\"\r\nContent-Type: image/jpeg\r\n\r\n\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW--");
req.end();
```

### HTTP
```http
POST /ppe HTTP/1.1
Host: 127.0.0.1:8081
Cache-Control: no-cache
Postman-Token: 89097fca-0a66-0986-1703-445b1d39d8fd
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="options"

{
  "detectPPE": true,
  "detectFaces": true,
  "detectPersons": true,
  "detectBodyParts": true,
  "ppeThreshold": 0.5,
  "faceThreshold": 0.5,
  "personThreshold": 0.5,
  "bodyPartsThreshold": 0.5
}
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="image"; filename="example.jpg"
Content-Type: image/jpeg


------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

### PHP (pecl_http)
```php
<?php

$client = new http\Client;
$request = new http\Client\Request;

$body = new http\Message\Body;
$body->addForm(array(
  'options' => '{
  "detectPPE": true,
  "detectFaces": true,
  "detectPersons": true,
  "detectBodyParts": true,
  "ppeThreshold": 0.5,
  "faceThreshold": 0.5,
  "personThreshold": 0.5,
  "bodyPartsThreshold": 0.5
}'
), array(
  array(
    'name' => 'image',
    'type' => null,
    'file' => 'example.jpg',
    'data' => null
  )
));

$request->setRequestUrl('http://127.0.0.1:8081/ppe');
$request->setRequestMethod('POST');
$request->setBody($body);

$request->setHeaders(array(
  'postman-token' => '2b345f9a-6f66-9320-ff24-89848ecda6e4',
  'cache-control' => 'no-cache'
));

$client->enqueue($request)->send();
$response = $client->getResponse();

echo $response->getBody();
```

### PHP (cURL)
```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_PORT => "8081",
  CURLOPT_URL => "http://127.0.0.1:8081/ppe",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 30,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "POST",
  CURLOPT_POSTFIELDS => "------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"options\"\r\n\r\n{\n  \"detectPPE\": true,\n  \"detectFaces\": true,\n  \"detectPersons\": true,\n  \"detectBodyParts\": true,\n  \"ppeThreshold\": 0.5,\n  \"faceThreshold\": 0.5,\n  \"personThreshold\": 0.5,\n  \"bodyPartsThreshold\": 0.5\n}\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"image\"; filename=\"example.jpg\"\r\nContent-Type: image/jpeg\r\n\r\n\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW--",
  CURLOPT_HTTPHEADER => array(
    "cache-control: no-cache",
    "content-type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW",
    "postman-token: 7c380df6-d90a-f45a-7278-916e590d819d"
  ),
));

$response = curl_exec($curl);
$err = curl_error($curl);

curl_close($curl);

if ($err) {
  echo "cURL Error #:" . $err;
} else {
  echo $response;
}
```
### cURL
```shell
curl -X POST \
  http://127.0.0.1:8081/ppe \
  -H 'cache-control: no-cache' \
  -H 'content-type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW' \
  -H 'postman-token: fe54aec8-8301-9c7b-4bf3-9be8f5b7e1a1' \
  -F 'options={
  "detectPPE": true,
  "detectFaces": true,
  "detectPersons": true,
  "detectBodyParts": true,
  "ppeThreshold": 0.5,
  "faceThreshold": 0.5,
  "personThreshold": 0.5,
  "bodyPartsThreshold": 0.5
}' \
  -F image=@example.jpg
```

### wget
```shell
wget --quiet \
  --method POST \
  --header 'content-type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW' \
  --header 'cache-control: no-cache' \
  --header 'postman-token: d8749d72-eabb-84c3-f5c7-59ca6d5b98d3' \
  --body-data '------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name="options"\r\n\r\n{\n  "detectPPE": true,\n  "detectFaces": true,\n  "detectPersons": true,\n  "detectBodyParts": true,\n  "ppeThreshold": 0.5,\n  "faceThreshold": 0.5,\n  "personThreshold": 0.5,\n  "bodyPartsThreshold": 0.5\n}\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name="image"; filename="example.jpg"\r\nContent-Type: image/jpeg\r\n\r\n\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW--' \
  --output-document \
  - http://127.0.0.1:8081/ppe
```
