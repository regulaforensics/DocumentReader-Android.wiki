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

## Scenario

Set proper scenario. You can find information of how to get available scenarios [here](https://github.com/regulaforensics/DocumentReader-Android/wiki/Available-Scenarios):
```java
DocumentReader.Instance().processParams.scenario = "Barcode"
```
## Barcode Types
Set the types of [barcodes](https://github.com/regulaforensics/DocumentReader-Android/wiki/BarcodeType-description) that you wish to process:
```java
DocumentReader.Instance().processParams.doBarcodes = new String[]{BarcodeTypes.QR, BarcodeTypes.Barcode_1D}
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

## Filters
Set the list of the document ID's to process. All documents will be processed, if empty:
```java
DocumentReader.Instance().processParams.documentIDList = new int[]{-274257313, -2004898043}
```

If you read document which contains MRZ, all fields will be extracted. If you read document with OCR, you can set the list of [field types](https://github.com/regulaforensics/DocumentReader-Android/wiki/FieldType-description) that you wish to extract, other fields will be skipped during processing.  All fields will be extracted, if the _fieldTypesFilter_ is empty:
```java
DocumentReader.Instance().processParams.fieldTypesFilter = new int[]{eVisualFieldType.FT_DATE_OF_EXPIRY}
```