### Prepare database
For reduce your package size database (`db.dat` file) can be obtained from the network. In order to donwload `db.dat` file you should know its identifier, all database identifiers you can find on https://licensing.regulaforensics.com.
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
When operation is completed successfully, `db.dat` file will get to resources in the same way as if you add it manually. This operation should be run before initialization process.

### Update database
For getting always the latest version of database you can run autoupdate function:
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
When operation is completed successfully, `db.dat` file will get to resources after update and will be used in next initialization.

### Add database manually
You can manually add database to the project. First of all, follow the next link [licensing.regulaforensics.com](https://licensing.regulaforensics.com/), select page "Databases" and download `db.dat` file. After this you need to create `assets` and `Regula` folders in your project and add  `db.dat` file to `app/src/main/assets/Regula`  folder.