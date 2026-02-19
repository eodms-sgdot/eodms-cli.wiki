# Order & Download Images Using EODMS UI Search Results

## Step 1 - Get CSV From EODMS UI

Before running the script: 

- Go to the [EODMS UI](https://www.eodms-sgdot.nrcan-rncan.gc.ca/index-en.html)
- Search for the images you'd like to order
- [Save the search results into a CSV file](https://wiki.gccollab.ca/EODMS_How-To_Guide#Is_it_possible_to_export_the_results_including_geometry_.28i.e._spatial_info.29).

## Step 2 - Start Script

Start the script by running ```python eodms_cli.py``` in a command-prompt or terminal (or ```python3 eodms_cli.py``` if you have multiple installs of Python).

> **NOTE**: If you would like to use a shapefile, install the **GDAL Python package** before running the script.

## Step 3 - Enter Username & Password

Enter your username and password when prompted. 

You will be asked if you wish to store the username and password for a future session. If you choose yes, you will not be prompted for credentials in any future sessions. All credentials are stored in the "[/~/.eodms/config.ini file](./Config-File#username)" (the password is encrypted). 

If you wish to replace the default username and password, use the `--configure` flag (see [Set Credentials](./Config-File#set-credentials)).

## Step 4 - Choose Process Option

When prompted ```What would you like to do?```, enter ```2```.

## Step 5 - Enter the CSV File

You'll be asked to enter the relative or absolute path of the CSV file obtained from the EODMS UI.

> **NOTE**: If you drag-and-dropped the file onto the batch file in Step 2, you will not be asked for the CSV file.

## Step 6 - Enter Output File

Enter the relative or absolute path of the output file which will contain the images as polygons or list with metadata. Leave it blank for no output file.

The output file can be CSV (for only a list), GeoJSON, KML, GML or Shapefile (requires GDAL Python package).

## Step 7 - Suppress Ordering

Enter `yes` if you only want to return the results of the query and not actually order the images. If you choose to suppress ordering, step 10 will be skipped.

## Processing

### Search to Retrieve Image Records

The script will use the information from the CSV file to locate the proper image records in the RAPI.

### Order(s) Submitted

Next, the orders will be submitted to the DDS API. The script will continue to check the order in the DDS using Item UUID based on an interval provided by the API request (`suggested_retry_interval`).

Some image requests will return with status `ItemsRestoring`. If this occurs, images will take about 12 hours to become available. The item will be added to a ItemsRestored.csv file in the "results" folder. The user can run [Process 4](./Process-4) with the ItemsRestored.csv file to download the restored images at a later time.

### Image(s) Download

Once the images are ready for download (status is `Available`), they will be downloaded to the "downloads" folder using the link provided by the DDS API request.
	
> **NOTE**: A different "downloads" folder can be set in the "[/~/.eodms/config.ini" file](./Config-File).

### Results

If you entered an output geospatial file in Step 8, the file should exist in the path you specified.
