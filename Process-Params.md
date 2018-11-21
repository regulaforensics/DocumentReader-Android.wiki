# Process Params
## Multipage Processing

Multipage processing allows to read more than one page. Turn on/off multipage:
```java
DocumentReader.Instance().processParams.multipageProcessing = true/false
```

## Date Format

You can change the format string of displayed dates in the results. Mask examples: "dd/mm/yyyy", "mm/dd/yyyy", "dd-mm-yyyy", "mm-dd-yyyy", "dd/mm/yy":
```java
DocumentReader.Instance().processParams.dateFormat = "dd-mm-yyyy"
```
or
```java
DateFormat formatter = DateFormat.getDateInstance(3, Locale.getDefault());  
DocumentReader.Instance().processParams.dateFormat = ((SimpleDateFormat)formatter).toLocalizedPattern().toUpperCase()
```

## Logs
If set, CORE logs will be written to logcat:
```java
DocumentReader.Instance().processParams.logs = true/false
```

If set, input images will be saved (in case of reading problems). Turn on/off images saving:
```java
DocumentReader.Instance().processParams.debugSaveImages = true/false
```

If set, deep logs will be saved (in case of reading problems). Turn on/off logs saving:
```java
DocumentReader.Instance().processParams.debugSaveLogs = true/false
```

If set, input images will be cropped and saved. Turn on/off image saving:
```java
DocumentReader.Instance().processParams.debugSaveCroppedImages = true/false
```

Allows you to get the path to the folder of the current session. Before using this, enable save logs. Each new session provides different path:
```java
DocumentReader.Instance().processParams.sessionLogFolder
```

## Default Scenario

Set proper scenario by default. You can find information of how to get available scenarios [here](https://github.com/regulaforensics/DocumentReader-Android/wiki/Available-Scenarios):
```java
DocumentReader.Instance().processParams.scenario = "Barcode"
```

## Torch
True when torch is not corrected to device:
```java
DocumentReader.Instance().processParams.torchDisabled = true/false
```

## RFID-chip
RFID-chip reading parametrs:
```java
DocumentReader.Instance().processParams.rfidScenario
```