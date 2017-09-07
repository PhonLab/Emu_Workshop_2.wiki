# How to add a formant track to an existing Emu Database:

* First load the db
    ```{r}
    require(emuR)
    load_emuDB("path to your database")
    ```
* Then add the ssff track and save it to the database

    ```{r}
    add_ssffTrackDefinition(emuDBhandle = test_DB, 
                                   name = "FORMANTS", 
                             columnName = "fm",
                          fileExtension = "fms")
    ```

* Then we need to edit the emu config file in the database 