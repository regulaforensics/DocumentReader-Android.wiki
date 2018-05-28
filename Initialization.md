The **DocumentReader** initialization **works** fully **offline**. It simply use license file that you can get here: [licensing.regulaforensics.com](https://licensing.regulaforensics.com/). You should add that file to your project.

```java
//Reading the license from raw resource file
InputStream licInput = getResources().openRawResource(R.raw.regula);
int available = licInput.available();
byte[] license = new byte[available];
//noinspection ResultOfMethodCallIgnored
licInput.read(license);

DocumentReader.Instance().initializeReader(MainActivity.this, license, new DocumentReader.DocumentReaderInitCompletion() {
                @Override
                public void onInitCompleted(boolean success, String error) {
                    if(success){
                        //initialization successful
                    }
                    else {
                        //Initialization was not successful
                    }
                }
            });
```