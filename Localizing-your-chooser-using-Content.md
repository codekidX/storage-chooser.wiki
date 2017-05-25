You can easily localize your chooser with Content class.

```

       // ----------------- Localization -------------------
        Content c = new Content();
       c.setCreateLabel("Create");
       c.setInternalStorageText("My Storage");
       c.setCancelLabel("Cancel");
       c.setSelectLabel("Select");
       c.setOverviewHeading("Choose Drive");

       builder.withActivity(this)
              .withFragmentManager(getFragmentManager())
              .withContent(c);

```