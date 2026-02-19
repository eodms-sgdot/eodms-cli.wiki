# Search, order & download images using an AOI and/or filters

## Step 1 - Start Script

Start the script by running ```python eodms_cli.py``` in a command-prompt or terminal (or ```python3 eodms_cli.py``` if you have multiple installs of Python).

> **NOTE**: If you would like to use a shapefile, install the **GDAL Python package** before running the script.

## Step 2 - Enter Username & Password

Enter your username and password when prompted. 

You will be asked if you wish to store the username and password for a future session. If you choose yes, you will not be prompted for credentials in any future sessions. All credentials are stored in the "[/~/.eodms/config.ini file](./Config-File#username)" (the password is encrypted). 

If you wish to replace the default username and password, use the `--configure` flag (see [Set Credentials](./Config-File#set-credentials)).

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

Next, you'll be asked for the search filters for each collection you specified in step 4. See [Filters](./Script-Parameters#filters) for more information on entering filters.

## Step 7 - Enter Date Range

Enter the date range. If you want to search all years, leave blank.
	
- A date range can be entered or a statement representing a time-frame from the current time (ex: ```24 hours```).
- If entering date ranges, use a dash for the range.
- The entry can have multiple ranges separated by a comma (ex: ```20200601-20200701,20201013-20201113```).
- The date range can also include a time, separated by a T (ex: ```20200701T153455-20200801T000545```). Make sure the time is in UTC.
- Date format is ```yyyymmdd``` or ```yyyymmddThhmmss```.

## Step 8 - Enter Output File

Enter the relative or absolute path of the output file which will contain the images as polygons or list with metadata. Leave it blank for no output file.

The output file can be CSV (for only a list), GeoJSON, KML, GML or Shapefile (requires GDAL Python package).

## Step 9 - Suppress Ordering

Enter `yes` if you only want to return the results of the query and not actually order the images. If you choose to suppress ordering, step 10 will be skipped.

## Step 10 - Enter Maximum Images

Enter the maximum number of images you'd like to order/download (leave blank if you wish for no limit).

## Processing

### Search

The process will first get a hit count from the RAPI based on the filters provided. 

If no maximum number is specified (Step 10) and the hit count exceeds 1500, a warning will appear saying the RAPI will probably timeout and the user should enter filters to narrow down the results. The user will then be prompted if they would like to get the latest 1500 results from the RAPI.

If a value was specified for maximum number of images (Step 10), the query sent to the RAPI will have the parameter `maxResults` set to maximum images.

### Order(s) Submitted

Next, the orders will be submitted to the DDS API. The script will continue to check the order in the DDS using Item UUID based on an interval provided by the API request (`suggested_retry_interval`).

Some image requests will return with status `ItemsRestoring`. If this occurs, images will take about 12 hours to become available. The item will be added to a ItemsRestored.csv file in the "results" folder. The user can run [Process 4](./Process-4) with the ItemsRestored.csv file to download the restored images at a later time.

### Image(s) Download

Once the images are ready for download (status is `Available`), they will be downloaded to the "downloads" folder using the link provided by the DDS API request.
	
> **NOTE**: A different "downloads" folder can be set in the "[/~/.eodms/config.ini" file](./Config-File).

### Results

If you entered an output file in Step 8, the file should exist in the path you specified.
