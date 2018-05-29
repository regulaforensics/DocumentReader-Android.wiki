If you want to read document from gallery, you should make sure that your app has permissions to read from external storage. You can check it using next code:
```java
//checking for image browsing permissions
if (ContextCompat.checkSelfPermission(MainActivity.this,
    Manifest.permission.READ_EXTERNAL_STORAGE)
    != PackageManager.PERMISSION_GRANTED) {

    ActivityCompat.requestPermissions(MainActivity.this,
            new String[]{Manifest.permission.READ_EXTERNAL_STORAGE},
            PERMISSIONS_REQUEST_READ_EXTERNAL_STORAGE);
} else {
    //start image browsing
    createImageBrowsingRequest();
}
```