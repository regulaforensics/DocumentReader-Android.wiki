After [Initialization](https://github.com/regulaforensics/DocumentReader-Android/wiki/Initialization) and [Setup](https://github.com/regulaforensics/DocumentReader-Android/wiki/Setup-Scenario) was finished you could start document scanning process:

```java
//starting video processing
DocumentReader.Instance().showScanner(new DocumentReader.DocumentReaderCompletion() {
    @Override
    public void onCompleted(int i, DocumentReaderResults documentReaderResults, String s) {
           //processing is finished, all results are ready
           if (action == DocReaderAction.COMPLETE) { 
  
           }                
    } else {
        //something happened before all results were ready
        if(action==DocReaderAction.CANCEL){
            Toast.makeText(MainActivity.this, "Scanning was cancelled",Toast.LENGTH_LONG).show();
        } else if(action == DocReaderAction.ERROR){
            Toast.makeText(MainActivity.this, "Error:" + error, Toast.LENGTH_LONG).show();
        }
    }
});
```

During scanning process we return result in completion block from each camera shot with different current action (enum DocReaderAction):
* **complete** - scanning process was finished
* **process** - scanning process is not finished, you could get intermediate result from completion block
* **cancel** - scanning was cancelled by user