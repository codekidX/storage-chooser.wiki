## What is this ?

Often you want the users just to choose between _Internal_ or _SDCard_ storage locations and you want to maintain the same path structure for both these storages. Let's see how we can do that.

### Builder from the Getting-Started page

```
StorageChooserBuilder.Builder builder = new StorageChooserBuilder.Builder()
.withActivity(MainActivity.this)
.withFragmentManager(getSupportFragmentManager())
.withMemoryBar(true)
.build();


builder.show();
```

Adding the below function will produce a log output of your predefined path. **Pre defined** path is something that you as a developer define and not the user to save and operate on your app/working directory.

* **withPredefinedPath(String path)**

-> Here if we pass _"/Download/Codekidlabs"_ , it will be appended to the internal/SdCard storage directory when user selects their storage.