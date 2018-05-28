DocumentReader SDK is provided ability to recognize data from image.

First of all, you need to [check image browsing permissions](https://github.com/regulaforensics/DocumentReader-Android/wiki/Required-permissions).

Start Intent for getting image:

```java
// creates and starts image browsing intent
// results will be handled in onActivityResult method
private void createImageBrowsingRequest() {
   Intent intent = new Intent();
   intent.setType("image/*");
   intent.putExtra(Intent.EXTRA_ALLOW_MULTIPLE, true);
   intent.setAction(Intent.ACTION_GET_CONTENT);
   startActivityForResult(Intent.createChooser(intent, "Select Picture"), REQUEST_BROWSE_PICTURE);
}
```

Handle image browsing results:

```java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
   super.onActivityResult(requestCode, resultCode, data);

   if (resultCode == RESULT_OK) {
       //Image browsing intent processed successfully
       if (requestCode == REQUEST_BROWSE_PICTURE){
          if (data.getData() != null) {
             Uri selectedImage = data.getData();
             Bitmap bmp = getBitmap(selectedImage, 1920, 1080);

             DocumentReader.Instance().recognizeImage(bmp, completion);
          }
       }
   }
}
```

[Handle scan results](https://github.com/regulaforensics/DocumentReader-Android/wiki/Handle-scan-results):

```java
private DocumentReader.DocumentReaderCompletion completion = new DocumentReader.DocumentReaderCompletion() {
        @Override
        public void onCompleted(int action, DocumentReaderResults results, String error) {

        }
}
```