# Order and download a single or set of images using Record IDs

## Step 1 - Start Script

Start the script by running ```python eodms_cli.py``` in a command-prompt or terminal (or ```python3 eodms_cli.py``` if you have multiple installs of Python).

## Step 2 - Enter Username & Password

Enter your username and password when prompted. 

You will be asked if you wish to store the username and password for a future session. If you choose yes, you will not be prompted for credentials in any future sessions. All credentials are stored in the "[/~/.eodms/config.ini file](./Config-File#username)" (the password is encrypted). 

If you wish to replace the default username and password, use the `--configure` flag (see [Set Credentials](./Config-File#set-credentials)).

## Step 3 - Choose Process Option

When prompted ```What would you like to do?```, enter ```3```.

## Step 4 - Enter Record ID(s)

Enter either a single or set of Record IDs. Start the list with the Collection Id followed by a colon and then a list of Record Ids separated by a vertical line. For a set of images from another Collection, separate with a comma.

Example: ```RCMImageProducts:7625368|25654750,NAPL:3736869|3461015```

## Step 5 - Enter Output File

Enter the relative or absolute path of the output file which will contain the images as polygons or list with metadata. Leave it blank for no output file.

The output file can be CSV (for only a list), GeoJSON, KML, GML or Shapefile (requires GDAL Python package).

## Processing

### Search

Once the image search results are ready, the number of results will be shown and you'll be asked if you'd like to continue.
	
- This is due to the possible large number of images returned in the results.

### Order(s) Submitted

Next, the orders will be submitted to the DDS API. The script will continue to check the order in the DDS using Item UUID based on an interval provided by the API request (`suggested_retry_interval`).

Some image requests will return with status `ItemsRestoring`. If this occurs, images will take about 12 hours to become available. The item will be added to a ItemsRestored.csv file in the "results" folder. The user can run [Process 4](./Process-4) with the ItemsRestored.csv file to download the restored images at a later time.

### Image(s) Download

Once the images are ready for download (status is `Available`), they will be downloaded to the "downloads" folder using the link provided by the DDS API request.

> **NOTE**: A different "downloads" folder can be set in the "[/~/.eodms/config.ini" file](./Config-File).

### Results

If you entered an output geospatial file in Step 5, the file should exist in the path you specified.