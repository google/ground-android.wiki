To peek at the local datastore:

1. Run Ground on an emulator created using a debug (non-prod) system image: in Android Studio, Tools > AVD manager, then Create Virtual Devices and select an image that ends with "(Google APIs)" from "x86 images" (not "Google Play).

2. Run sqlite3 client in adb shell as root:

    ```sh
    $ adb shell "su root sqlite3 /data/data/com.google.android.gnd/databases/gnd.db"
    ```

3. Interact with the database using SQL:

    ```sql
    .tables
    .schema feature
    select * from feature;
    ```

Press Ctrl-D to exit SQLite shell.

Alternatively, you can execute SQL directly from command-line shell in a single step:

```sh
$ adb shell \
    "su root sqlite3 /data/data/com.google.android.gnd/databases/gnd.db --cmd \
    'select * from feature';"
```
