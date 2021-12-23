# Run Only a Search Based On AOI and Input Parameters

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

When prompted ```What would you like to do?```, enter ```4```.

## Step 4 - Select Collection(s)

Enter the number corresponding to the collections you'd like to query, separating each with a comma.

## Step 5 - Enter AOI File

You'll be asked to enter the relative or absolute path of an AOI file containing one or more features.

The AOI file can be a GML, KML GeoJSON or Shapefile (Shapefiles require the GDAL Python package).

> **NOTE**: If you drag-and-dropped a file onto the batch file in Step 1, you will not be asked to enter an AOI file.

> **NOTE**: As of version 2.2.0, the AOI input is no longer required.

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

## Processing

### Search & Results

The script will run a query using the RAPI and export the results in a CSV file in the "results" folder (or whichever folder is specified in the [configuration file](Config-File#results)).

If you entered an output geospatial file in Step 8, the file should exist in the path you specified.
