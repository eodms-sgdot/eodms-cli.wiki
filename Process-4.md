# Downloads Restored Items 

## Step 1 - Start Script

Start the script by running ```python eodms_cli.py``` in a command-prompt or terminal (or ```python3 eodms_cli.py``` if you have multiple installs of Python).

> **NOTE**: If you would like to use a shapefile, install the **GDAL Python package** before running the script.

## Step 2 - Enter Username & Password

Enter your username and password when prompted. 

You will be asked if you wish to store the username and password for a future session. If you choose yes, you will not be prompted for credentials in any future sessions. All credentials are stored in the "[/~/.eodms/config.ini file](./Config-File#username)" (the password is encrypted). 

If you wish to replace the default username and password, use the `--configure` flag (see [Set Credentials](./Config-File#set-credentials)).

## Step 3 - Choose Process Option

When prompted ```What would you like to do?```, enter ```4```.

## Step 4 - Enter Input JSON File

Enter the full path of the JSON file with the list of images being restored.

## Processing

### Image(s) Download

Once the images are ready for download (status is `Available`), they will be downloaded to the "downloads" folder using the link provided by the DDS API request.

> **NOTE**: A different "downloads" folder can be set in the "[/~/.eodms/config.ini" file](./Config-File).