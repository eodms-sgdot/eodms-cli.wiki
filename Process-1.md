# Search, order & download images using an AOI and/or filters

## Step 1 - Start Script

To start the script, you can do one of the following:

- Run the **eodms_orderdownload.bat** file.
- Drag-and-drop an AOI file onto the **eodms_orderdownload.bat** file (this will skip Step 4).
- Run ```python eodms_orderdownload.py``` in a command-prompt or terminal (or ```python3 eodms_orderdownload.py``` if you have multiple installs of Python).

> **NOTE**: If you would like to use a shapefile, install the **GDAL Python package** before running the script.

## Step 2 - Enter Username & Password

Enter your username and password when prompted. 

You will be asked if you wish to store the username and password for a future session. If you choose yes, you will not be prompted for credentials in any future sessions. All credentials are stored in the "[config.ini file](Config-File#username)" (the password is encrypted). If you wish to replace the default username and password, remove the values from the [configuration file](Config-File#username), leaving the keys with equal signs, and the script will prompt you again.

## Step 3 - Choose Process Option

When prompted ```What would you like to do?```, enter ```1``` (or press enter as ```1``` is the default).

## Step 4 - Select Collection(s)

Enter the number corresponding to the collections you'd like to query, separating each with a comma.

## Step 5 - Enter AOI

You'll be asked to enter the relative or absolute path of an AOI file containing one or more features.

The AOI file can be a GML, KML GeoJSON or Shapefile (Shapefiles require the GDAL Python package) or a WKT polygon.

> **NOTE**: If you drag-and-dropped a file onto the batch file in Step 1, you will not be asked to enter an AOI file.

> **NOTE**: As of version 2.2.0, the input AOI is no longer required.

## Step 6 - Enter Search Filters

Next, you'll be asked for the search filters for each collection you specified in step 4. See [Filters](Script-Parameters#filters) for more information on entering filters.

## Step 7 - Enter Date Range

Enter the date range. If you want to search all years, leave blank.
	
- A date range can be entered or a statement representing a time-frame from the current time (ex: ```24 hours```).
- If entering date ranges, use a dash for the range.
- The entry can have multiple ranges separated by a comma (ex: ```20200601-20200701,20201013-20201113```).
- The date range can also include a time, separated by a T (ex: ```20200701T153455-20200801T000545```). Make sure the time is in UTC.
- Date format is ```yyyymmdd``` or ```yyyymmddThhmmss```.

## Step 8 - Enter Output Geospatial File

Enter the relative or absolute path of the output geospatial file which will contain the images as polygons with metadata. Leave it blank for no output file.

The output file can be GeoJSON, KML, GML or Shapefile (requires GDAL Python package).

## Step 9 - Enter Total Images

Enter the total number of images you'd like to order/download (leave blank if you wish for no limit).

## Step 10 - Enter Images Per Order

Enter the total number of images you'd like for each order (leave blank for the maximum which is set to 100 by the EODMS).

## Step 11 - Enter Order Priority

Enter the priority level for the orders. Options are 'Low', 'Medium', 'High' and 'Urgent'. The default is 'Medium'.

## Processing

### Search

Once the image search results are ready, the number of results will be shown and you'll be asked if you'd like to continue.
	
- This is due to the possible large number of images returned in the results.
- If you chose to enter a total number of images in Step 7, this question will not be asked and ordering will commence.

### Order(s) Submitted

Next, the orders will be submitted to the RAPI.

Once the orders have been submitted, the script will continue to run until the images are ready for downloading (or if they fail) or until you press **Ctrl-C**.

### Image(s) Download

Once the images are ready for download, they will be downloaded to the "downloads" folder in a folder with the date and time the script was started (ex: "20201215_165428").
	
> **NOTE**: A different "downloads" folder can be set in the "[config.ini" file](Config-File).

> **NOTE**: If the image file already exists in the download location, it will not be downloaded again.

### Results

When the script has finished all downloads, you can find a CSV file containing the information for the downloaded images. This CSV file can be used to download the images again (see [Process 3](Process-3)).

If you entered an output geospatial file in Step 8, the file should exist in the path you specified.
