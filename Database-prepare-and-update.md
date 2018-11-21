# Database prepare and update

### Prepare database
For reduce your package size database (db.dat file) can be obtained from network. For donwload db.dat file you should know his identifier, all database identifiers you could find on https://licensing.regulaforensics.com.
```java
DocumentReader.Instance().prepareDatabase(getApplicationContext(), "Full", new  
  DocumentReader.DocumentReaderPrepareCompletion() {  
    @Override  
    public void onPrepareProgressChanged(int progress) {  
    //get progress update
    }  
  
    @Override  
    public void onPrepareCompleted(boolean status, String error) {  
      //database downloaded
    }  
  });
```
When operation completed with successful status db.dat file will get to resources as the same way as you adding it manually. This operation should be run before initialization process.

### Update database
For gets always updated version of database you could run autoupdate function:
```java
DocumentReader.Instance().runAutoUpdate(getApplicationContext(), "Full", new  
  DocumentReader.DocumentReaderPrepareCompletion() {  
    @Override  
    public void onPrepareProgressChanged(int progress) {  
	  //get progress update
    }  
  
    @Override  
    public void onPrepareCompleted(boolean status, String error) {  
        //database update completed
    }  
  });
```
When operation completed with successful status db.dat file will get to resources as update and will be used in next initialization.