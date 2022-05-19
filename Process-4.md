# Downloads Order Items with Status AVAILABLE_FOR_DOWNLOAD

## Step 1 - Start Script

To start the script, you can do one of the following:

- Run the **eodms_cli.bat** file.
- Run ```python eodms_cli.py``` in a command-prompt or terminal (or ```python3 eodms_cli.py``` if you have multiple installs of Python).

> **NOTE**: If you would like to use a shapefile, install the **GDAL Python package** before running the script.

## Step 2 - Enter Output Geospatial File

Enter the relative or absolute path of the output geospatial file which will contain the images as polygons with metadata. Leave it blank for no output file.

The output file can be GeoJSON, KML, GML or Shapefile (requires GDAL Python package).

## Processing

### Downloads Order Items with Status AVAILABLE_FOR_DOWNLOAD

The script will get a list of order items with status AVAILABLE_FOR_DOWNLOAD and then download those images.

If you entered an output geospatial file in Step 2, the file should exist in the path you specified.
