DocumentReader libraries are available in our [Maven repository](http://maven.regulaforensics.com/RegulaDocumentReader/com/regula/documentreader/). To install them, simply add the following lines to your project `build.gradle`

```gradle
implementation ('com.regula.documentreader:api:+aar'){
	transitive = true
}
```

And one of library depend on functionality which you want and license abilities:

Loading **Full** library edition (for **x86** architecture):
```gradle
implementation 'com.regula.documentreader.fullrfid:core:+@aar'
```

Loading **Full** library edition (for **ARMv7** architecture):
```gradle
implementation 'com.regula.documentreader.full:core:+@aar'
```

Loading **Core** library edition:
```gradle
implementation 'com.regula.documentreader.core:core:+@aar'
```

Loading **Bounds** library edition:
```gradle
implementation 'com.regula.documentreader.bounds:core:+@aar'
```

Loading **Barcode** library edition:
```gradle
implementation 'com.regula.documentreader.barcode:core:+@aar'
```

Loading **MRZ** library edition:
```gradle
implementation 'com.regula.documentreader.mrz:core:+@aar'
```

Loading **MRZ-Barcode** library edition:
```gradle
implementation 'com.regula.documentreader.barcodemrz:core:+@aar'
```

Loading **OCR** library edition:
```gradle
implementation 'com.regula.documentreader.ocrandmrz:core:+@aar'
```

Loading **Bank Card** library edition:
```gradle
implementation 'com.regula.documentreader.creditcard:core:+@aar'
```