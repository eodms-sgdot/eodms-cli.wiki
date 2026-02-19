The **eodms_cli.py** script is used to search, order and download imagery from the EODMS using the REST API (RAPI) service and DDS API.

## Requirements

### Python

The latest version (4.0.0) of eodms_cli.py are designed using **Python 3.10**.

### Python Packages

| Package Name    | Use                                                       | URL                                         |
|-----------------|-----------------------------------------------------------|---------------------------------------------|
| py-eodms-rapi   | The EODMS RAPI Python package.                            | https://pypi.org/project/py-eodms-rapi/     |
| py-eodms-dds    | The EODMS DDS API Python package.                         | https://github.com/eodms-sgdot/py-eodms-dds |
| Requests        | Used to access the RAPI URL.                              | https://pypi.org/project/requests/          |
| dateparser      | Used to parse a date like "24 hours".                     | https://pypi.org/project/dateparser/        |
| geomet          | Used to import WKT geometry text.                         | https://pypi.org/project/geomet/            |
| click           | Used for the command-line input.                          | https://pypi.org/project/click/             |
| shapely         | Used to determine the percentage of overlap with the AOI. | https://pypi.org/project/Shapely/           |
| python-dateutil | Used to parse dates.                                      | https://pypi.org/project/python-dateutil/   |
| tqdm            | Used to access the RAPI and download files.               | https://pypi.org/project/tqdm/              |
| numpy           | Used to close polygons.                                   | https://pypi.org/project/numpy/             |
| colorama        | Used to colourize the output text to terminal.            | https://pypi.org/project/colorama/          |
| packaging       | Used to determine proper versions.                        | https://pypi.org/project/packaging/         |
| GDAL            | (Optional) Only required when using AOI shapefiles.       | https://pypi.org/project/GDAL/              |

## Processes

The script has 5 processes for ordering and downloading images:

1. [Search, order & download images using an AOI and/or filters](Process-1)
	
	- This option runs the full process using an AOI and/or a set of filters: querying the RAPI, ordering and downloading images using the DDS API.
	
2. [Order & download images using EODMS UI search results](Process-2) (CSV file)
	
	- This option is used for ordering and downloading images already determined using the [EODMS UI](https://www.eodms-sgdot.nrcan-rncan.gc.ca/index-en.html).
	
3. [Order and download a single or set of images using Record IDs](Process-3)

4. [Download requests that had status ItemsRestoring using ItemsRestored.csv file](Process-4)

5. [Order and download a SAR Toolbox request](Process-5) (for authorized users only)

## Input File/AOI

For an input, the script accepts one of the following:

- An **AOI file with a polygon** (Shapefile, GeoJSON, GML or KML) or an AOI polygon in WKT format (processes 1 & 3).
- A **CSV file** containing results **exported from the [EODMS UI](https://www.eodms-sgdot.nrcan-rncan.gc.ca/index-en.html)** (process 2).

## Other Parameters

The script contains other parameters which help to limit the scope of a search (only when using an AOI):

1. You must provide at least 1 **collection**. However, you also have the choice to search multiple collections.
2. You can specify a **date range** to narrow your search by a given time.
3. You can also specify the **maximum number of images** you'd like to order/download.

## Query

All image queries use the RAPI search service at https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search (see [Wiki - Advanced Search](https://github.com/nrcan-eodms-sgdot-rncan/eodms-rapi-orderdownload/wiki/Directly-Accessing-the-EODMS-REST-API#rapi---advanced-search) for more info).

If an **AOI file** is provided, the script will query the RAPI for any images, within a given collection or collections, which intersect the AOI.

If a **EODMS CSV file** is used, the script will extract the entries from the file and query the RAPI for the proper image information.

The process will first get a hit count from the RAPI based on the filters provided.

Next, it will get a list of items from the RAPI up to the **maximum number of images** specified.

If no maximum number is specified and the hit count exceeds 1500, a warning will appear saying the RAPI will probably timeout and the user should enter filters to narrow down the results. The user will then be prompted if they would like to get the latest 1500 results from the RAPI.

## Order

Once the RAPI returns search results, the script submits these images to the DDS API using the item endpoint (`https://www.eodms-sgdot.nrcan-rncan.gc.ca/dds/v1/item/{catalog}/{collection}/{item_uuid}`).

## Download

Next, the script will download all the images as they become available for download.
