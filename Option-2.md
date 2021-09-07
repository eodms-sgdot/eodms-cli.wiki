## Option 2 - Order & Download Images Using EODMS UI Search Results

### Step 1 - Get CSV From EODMS UI

Before running the script: 

- Go to the [EODMS UI](https://www.eodms-sgdot.nrcan-rncan.gc.ca/index-en.html)
- Search for the images you'd like to order
- [Save the search results into a CSV file](https://wiki.gccollab.ca/EODMS_How-To_Guide#Is_it_possible_to_export_the_results_including_geometry_.28i.e._spatial_info.29).

### Step 2 - Start Script

To start the script, you can do one of the following:

- Run the **eodms_orderdownload.bat** file.
- Drag-and-drop the CSV file onto the **eodms_orderdownload.bat** file (this will skip Step 5).
- Run ```python eodms_orderdownload.py``` in a command-prompt or terminal (or ```python3 eodms_orderdownload.py``` if you have multiple installs of Python).

> **NOTE**: If you would like to use a shapefile, install the **GDAL Python package** before running the script.

### Step 3 - Enter Username & Password

Enter your username and password when prompted. 

You will be asked if you wish to store the username and password for a future session. If you choose yes, you will not be prompted for credentials in any future sessions. All credentials are stored in the "[config.ini file](config.md-username)" (the password is encrypted). If you wish to replace the default username and password, remove the values from the [configuration file](config.md-username), leaving the keys with equal signs, and the script will prompt you again.

### Step 4 - Choose Process Option

When prompted ```What would you like to do?```, enter ```2```.

### Step 5 - Enter the CSV File

You'll be asked to enter the relative or absolute path of the CSV file obtained from the EODMS UI.

> **NOTE**: If you drag-and-dropped the file onto the batch file in Step 2, you will not be asked for the CSV file.

### Step 6 - Enter Output Geospatial File

Enter the relative or absolute path of the output geospatial file which will contain the images as polygons with metadata. Leave it blank for no output file.

The output file can be GeoJSON, KML, GML or Shapefile (requires GDAL Python package).

### Step 7 - Enter Images Per Order

Enter the total number of images you'd like for each order (leave blank for the maximum which is set to 100 by the EODMS).

### Step 8 - Enter Order Priority

Enter the priority level for the orders. Options are 'Low', 'Medium', 'High' and 'Urgent'. The default is 'Medium'.

### Processing

#### Search to Retrieve Image Records

The script will use the information from the CSV file to locate the proper image records in the RAPI.

#### Order(s) Submitted

Next, the orders will be submitted to the RAPI.

Once the orders have been submitted, the script will continue to run until the images are ready for downloading (or if they fail) or until you press **Ctrl-C**.

#### Image(s) Download

Once the images are ready for download, they will be downloaded to the "downloads" folder in a folder with the date and time the script was started (ex: "20201215_165428").
	
> **NOTE**: A different "downloads" folder can be set in the "[config.ini" file](config.md).

> **NOTE**: If the image file already exists in the download location, it will not be downloaded again.

#### Results

When the script has finished all downloads, you can find a CSV file containing the information for the downloaded images. This CSV file can be used to download the images again (see [Option 3](Option-3.md)).

If you entered an output geospatial file in Step 8, the file should exist in the path you specified.
