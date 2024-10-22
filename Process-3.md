# Order and download a single or set of images using Record IDs

## Step 1 - Start Script

Start the script by running ```python eodms_cli.py``` in a command-prompt or terminal (or ```python3 eodms_cli.py``` if you have multiple installs of Python).

## Step 2 - Enter Username & Password

Enter your username and password when prompted. 

You will be asked if you wish to store the username and password for a future session. If you choose yes, you will not be prompted for credentials in any future sessions. All credentials are stored in the "[/~/.eodms/config.ini file](Config-File#username)" (the password is encrypted). If you wish to replace the default username and password, remove the values from the [configuration file](Config-File#username), leaving the keys with equal signs, and the script will prompt you again.

## Step 3 - Choose Process Option

When prompted ```What would you like to do?```, enter ```3```.

## Step 4 - Enter Record ID(s)

Enter either a single or set of Record IDs. Start the list with the Collection Id followed by a colon and then a list of Record Ids separated by a vertical line. For a set of images from another Collection, separate with a comma.

Example: ```RCMImageProducts:7625368|25654750,NAPL:3736869|3461015```

## Step 5 - Enter Output Geospatial File

Enter the relative or absolute path of the output geospatial file which will contain the images as polygons with metadata. Leave it blank for no output file.

The output file can be GeoJSON, KML, GML or Shapefile (requires GDAL Python package).

## Step 6 - Enter Order Priority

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
	
> **NOTE**: A different "downloads" folder can be set in the "[/~/.eodms/config.ini" file](Config-File).

> **NOTE**: If the image file already exists in the download location, it will not be downloaded again.

### Results

When the script has finished all downloads, you can find a CSV file containing the information for the downloaded images. This CSV file can be used to download the images again (see [Process 5](Process-5)).

If you entered an output geospatial file in Step 5, the file should exist in the path you specified.