You can make some customization changes for default camera view

## Camera Frame

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_1_nexus5x-portrait.png)
Set thickness of document bounds border on the video preview (dp):
```java
DocumentReader.Instance().customization.cameraFrameBorderWidth
```

Hex string of document bounds border color in default state:
```java
DocumentReader.Instance().customization.cameraFrameDefaultColor
```

Hex string of document bounds border color in document detected state:
```java
DocumentReader.Instance().customization.cameraFrameActiveColor
```

Defines the shape of document bounds border. Use one of [`FrameShapeType`](FrameShapeType-description) members:
```java
DocumentReader.Instance().customization.cameraFrameShapeType = FrameShapeType.CORNER
```

Defines the length (dp) of the corner side in shape mode `FrameShapeType.CORNER`:
```java
DocumentReader.Instance().customization.cameraFrameLineLength
```
Frame is cropped by camera frame. Any changes with camera frame may alter scanning process. You can change the default camera frame view, even remove it. Discover [Functionality](Functionality#camera-frame) page to find out how to do it.

## Status Message

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_2_nexus5x-portrait.png)

Set a status message next to the frame:
```java
DocumentReader.Instance().customization.status
```

Turn on/off status message:
```java
DocumentReader.Instance().customization.showStatusMessages = true/false
```

Set the text font for the status message, so-called hint message:
```java
DocumentReader.Instance().customization.statusTextFont
```

Size of main text status (sp):
```java
DocumentReader.Instance().customization.statusTextSize
```

Hex string of main text status color:
```java
DocumentReader.Instance().customization.statusTextColor
```

Allows you to change the location of the status. For example, if you set the multiplier to 0.5 and the number of pixels by vertical is equal to 800, your message will be centralized and located at 200 px from top, i.e. (800 / 2) * 0.5 = 200 px. If multiplier is equal to 1, the message will be centered. If multiplier is equal to zero, default location will be used:
```java
DocumentReader.Instance().customization.statusPositionMultiplier = 0.5D
```

## Result Status Message

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_4_nexus5x-portrait.png)

Turn on/off result status message:
```java
DocumentReader.Instance().customization.showResultStatusMessages = true/false
```

Set the text font for the current status:
```java
DocumentReader.Instance().customization.resultStatusTextFont
```

Set the size of current text status (sp):
```java
DocumentReader.Instance().customization.resultStatusTextSize
```

Hex string of current text status color:
```java
DocumentReader.Instance().customization.resultStatusTextColor
```

Hex string of current text status background color:
```java
DocumentReader.Instance().customization.resultStatusBackgroundColor
```

Allows you to change the location of the results status. For example, if you set the multiplier to 0.5 and the number of pixels by vertical is equal to 800, your message will be centralized and located at 200 px from top, i.e. (800 / 2) * 0.5 = 200 px. If multiplier is equal to 1, the message will be centered. If multiplier is equal to zero, default location will be used:
```java
DocumentReader.Instance().customization.resultStatusPositionMultiplier = 0.5D
```

## Animation

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_5_nexus5x-portrait.png)

If set, animation showing how to position document will be displayed. Show/hide help animation:
```java
DocumentReader.Instance().customization.showHelpAnimation = true/false
```

If set, expecting page turn animation will be shown. Turn on/off next page animation:
```java
DocumentReader.Instance().customization.showNextPageAnimation = true/false
```

You can set image for help animation. If not set, default image will be used:
```java
DocumentReader.Instance().customization.helpAnimationImageID = R.drawable.icon
```

You can set front image for multipage animation. If not set, default image will be used:
```java
DocumentReader.Instance().customization.multipageAnimationFrontImage = R.drawable.icon
```

You can set back image for multipage animation. If not set, default image will be used:
```java
DocumentReader.Instance().customization.multipageAnimationBackImage = R.drawable.icon
```

## Visual Elements

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_6_nexus5x-portrait.png)

Hex string of visual elements color (one for all):
```java
DocumentReader.Instance().customization.tintColor
```

## Skip Button
![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot%20_10_nexus5x-portrait.png)
Set the background color to the multipage button:
```java
DocumentReader.Instance().customization.multipageButtonBackgroundColor
```

## Loading Indicator

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_7_nexus5x-portrait.png)

Hex string of loading indicator(s) color. You can see it if you press the capture button:
```java
DocumentReader.Instance().customization.activityIndicatorColor
```

## Background

![](https://raw.githubusercontent.com/regulaforensics/DocumentReader-Android/master/screenshots/Screenshot_8_nexus5x-portrait.png)

If set, background will be darkened around the document detection frame. Show/hide background mask:
```java
DocumentReader.Instance().customization.showBackgroundMask = true/false
```

Allows to set image within [camera frame](Customization#camera-frame):
```java
DocumentReader.Instance().customization.borderBackgroundImage = R.drawable.icon
```