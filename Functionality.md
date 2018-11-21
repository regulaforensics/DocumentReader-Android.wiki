## Camera Frame

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_1_nexus5x-portrait.png)

Set this setting to override default cropping frame on camera activity provided by scenario using one of **DocReaderFrame** members:
```java
DocumentReader.Instance().functionality.cameraFrame = DocReaderFrame.ID1
```

Frame is cropped by camera frame. If you set the camera frame to full screen, CORE will crop frame by phone borders. Using this setting may lead to lower performance because of huge frame size. Any changes which are connected with camera frame alter scanning process. You can also set the ![camera frame width](https://github.com/regulaforensics/DocumentReader-Android/wiki/Customization#camera-frame).

## Buttons

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_9_nexus5x-portrait.png)

Show/hide torch button:
```java
DocumentReader.Instance().functionality.showTorchButton = true/false
```

You can close camera view manually by using **DocumentReader.Instance().stopScanner()** function. Show/hide close button:
```java
DocumentReader.Instance().functionality.showCloseButton = true/false
```

_Capture_ allows to take picture and process as a single frame. Show/hide _capture_ button:
```java
DocumentReader.Instance().functionality.showCaptureButton = true/false
```

If set, capture button will be displayed after timeout:
```java
DocumentReader.Instance().functionality.showCaptureButtonAfterDelay = true/false
```

Delay in seconds after document was detected:
```java
DocumentReader.Instance().functionality.showCaptureButtonDelayFromDetect
```

Delay in seconds after camera was started:
```java
DocumentReader.Instance().functionality.showCaptureButtonDelayFromStart
```

If set, frame expanding button will be shown on video capture screen. Show/hide change frame button:
```java
DocumentReader.Instance().functionality.showChangeFrameButton = true/false
```

Show/hide skip next page button:
```java
DocumentReader.Instance().functionality.showSkipNextPageButton = true/false
```

## Motion Control

DocumentReader will receive data from Motion Sensor and pause scanning when device is moving. Turn on/off video capture motion control:
```java
DocumentReader.Instance().functionality.videoCaptureMotionControl = true/false
```

## Orientation

Defines orientation of activities by using one of **DocReaderOrientation** members:
```java
DocumentReader.Instance().functionality.orientation = DocReaderOrientation.PORTRAIT
```

## Single Frame Capturing

If set, as soon as document is located during video mode, picture will be taken and processed as single frame. It is used for devices with poor-quality video preview:
```java
DocumentReader.Instance().functionality.pictureOnBoundsReady = true/false
```
