## Simple Implementation

Just like a AlertDialog Builder this Chooser has a same structure of implementation. Please keep in mind that you'll implement this if you need the user to choose a directory for you to save your data. _**This is not a file picker.**_



### Initialize a builder

`
StorageChooser.Builder builder = new StorageChooser.Builder();
`

Now that your Builder is initialized you can pass the following parameters to the Storage Chooser.


* **withActivity(Activity activity)**

-> this is a **compulsary** parameter to pass. Since without this dialog will never show.

* **withFragmentManager(FragmentManager fm)**

-> passing activity will not be able to fetch the fragment manager of the support library. so pass the fragment manager by _getSupportFragmentManager()_ if you are extending _AppCompatActivity_.

* **withMemoryBar(boolean showMemoryBar)**

-> passing _true_ will show a nice memory bar with the storage dialog

* **build()**

-> this will build the Storage Chooser Dialog. 

At this point you can just show the dialog by


`
builder.show();
`
