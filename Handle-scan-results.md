After you completed scanning process you will get `DocumentReaderResults` instance. Result contains different result types: text results, graphic results, JSON results and other. If you know exactly what type of text data you will need to get (see [FieldType enum description](https://github.com/regulaforensics/DocumentReader-Android/wiki/FieldType-description)), the fastest way to get any information from `DocumentReaderResults` instance is use special functions:

```java
// Get full name
String name = results.getTextFieldValueByType(eVisualFieldType.FT_SURNAME_AND_GIVEN_NAMES);
// Get date of birth
String dateOfBirth = results.getTextFieldValueByType(eVisualFieldType.FT_DATE_OF_BIRTH);
```


Also you could get images from graphic fields by that way:
```java
// Get cropped portrait image
Bitmap portrait = results.getGraphicFieldImageByType(eGraphicFieldType.GF_PORTRAIT);
// Get document front side image
Bitmap documentImage = results.getGraphicFieldImageByType(eGraphicFieldType.GT_DOCUMENT_FRONT);
```

You could go through all text fields, `DocumentReaderTextField` instances. DocumentReaderTextField instance contains different `DocumentReaderValue` instances from different sources (MRZ, OCR, Barcode, RFID). So to get values faster you can use `getTextFieldValueByType` function:

```java
for(DocumentReaderTextField textField : results.textResult.fields) {
    String value = results.getTextFieldValueByType(textField.fieldType, textField.lcid);
}
```
