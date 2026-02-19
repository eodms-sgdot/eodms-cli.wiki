# Download Existing Orders Using a CSV File from a Previous Order Download Process

> **NOTE**: As of version 4.0.0, this process has be deprecated.

## Step 1 - Start Script

Start the script by running ```python eodms_cli.py``` in a command-prompt or terminal (or ```python3 eodms_cli.py``` if you have multiple installs of Python).

> **NOTE**: If you would like to use a shapefile, install the **GDAL Python package** before running the script.

## Step 2 - Enter Username & Password

Enter your username and password when prompted. 

You will be asked if you wish to store the username and password for a future session. If you choose yes, you will not be prompted for credentials in any future sessions. All credentials are stored in the "[config.ini file](Config-File#username)" (the password is encrypted). If you wish to replace the default username and password, remove the values from the [configuration file](Config-File#username), leaving the keys with equal signs, and the script will prompt you again.

## Step 3 - Choose Process Option

When prompted ```What would you like to do?```, enter ```5```.

## Step 4 - Enter the CSV File

You'll be asked to enter the relative or absolute path of the CSV file obtained from the EODMS UI.

> **NOTE**: If you drag-and-dropped the file onto the batch file in Step 1, you will not be asked for the CSV file.

## Step 5 - Enter Output Geospatial File

Enter the relative or absolute path of the output geospatial file which will contain the images as polygons with metadata. Leave it blank for no output file.

The output file can be GeoJSON, KML, GML or Shapefile (requires GDAL Python package).

## Processing

### Gets Existing Orders

The script will use the RAPI to retrieve the existing orders for the specified images.

### Image(s) Download

The images will be downloaded to the "downloads" folder in a folder with the date and time the script was started (ex: "20201215_165428").
	
> **NOTE**: A different "downloads" folder can be set in the "[config.ini" file](Config-File).

> **NOTE**: If the image file already exists in the download location, it will not be downloaded again.

### Results

When the script has finished all downloads, you can find a CSV file containing the information for the downloaded images. This CSV file can be used to download the images again.

If you entered an output geospatial file in Step 5, the file should exist in the path you specified.
