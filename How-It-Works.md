The **eodms_cli.py** script is used to search, order and download imagery from the EODMS using the REST API (RAPI) service.

## Requirements

### Python

The eodms_cli.py was designed using **Python 3.7** however it has been tested successfully in Python 3.6.10. Using a version prior to Python 3.6 is not recommended as the script will not work properly.

### Python Packages

| Package Name    | Use                                                       | URL                                       |
|-----------------|-----------------------------------------------------------|-------------------------------------------|
| py-eodms-rapi   | The EODMS RAPI Python package.                            | https://pypi.org/project/py-eodms-rapi/   |
| Requests        | Used to access the RAPI URL.                              | https://pypi.org/project/requests/        |
| dateparser      | Used to parse a date like "24 hours".                     | https://pypi.org/project/dateparser/      |
| geomet          | Used to import WKT geometry text.                         | https://pypi.org/project/geomet/          |
| click           | Used for the command-line input.                          | https://pypi.org/project/click/           |
| shapely         | Used to determine the percentage of overlap with the AOI. | https://pypi.org/project/Shapely/         |
| python-dateutil | Used to parse dates.                                      | https://pypi.org/project/python-dateutil/ |
| tqdm            | Used to access the RAPI and download files.               | https://pypi.org/project/tqdm/            |
| numpy           | Used to close polygons.                                   | https://pypi.org/project/numpy/           |
| colorama        | Used to colourize the output text to terminal.            | https://pypi.org/project/colorama/        |
| packaging       | Used to determine proper versions.                        | https://pypi.org/project/packaging/       |
| GDAL            | (Optional) Only required when using AOI shapefiles.       | https://pypi.org/project/GDAL/            |

## Processes

The script has 5 processes for ordering and downloading images:

1. [Search, order & download images using an AOI and/or filters](Process-1)
	
	- This option runs the full process using an AOI and/or a set of filters: querying the RAPI, ordering and downloading images.
	
2. [Order & download images using EODMS UI search results](Process-2) (CSV file)
	
	- This option is used for ordering and downloading images already determined using the [EODMS UI](https://www.eodms-sgdot.nrcan-rncan.gc.ca/index-en.html).
	
3. [Order and download a single or set of images using Record IDs](Process-3)

4. [Downloads order items with status AVAILABLE_FOR_DOWNLOAD](Process-4)

5. [Download existing orders using a CSV file from a previous order/download process](Process-5)

6. [Order and download a SAR Toolbox request](Process-6)

## Input File/AOI

For an input, the script accepts one of the following:

1. An **AOI file with a polygon** (Shapefile, GeoJSON, GML or KML) or an AOI polygon in WKT format (processes 1 & 3)
2. A **CSV file** containing results **exported from the [EODMS UI](https://www.eodms-sgdot.nrcan-rncan.gc.ca/index-en.html)** (process 2)
3. A **CSV file** from a **previous session** (process 4).

## Other Parameters

The script contains other parameters which help to limit the scope of a search (only when using an AOI):

1. You must provide at least 1 **collection**. However, you also have the choice to search multiple collections.
2. You can specify a **date range** to narrow your search by a given time.
3. You can also specify the **maximum number of images** you'd like to order/download as well as the **maximum number of order items per order**.

## Query

All image queries use the RAPI search service at https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search (see [Wiki - Advanced Search](https://github.com/nrcan-eodms-sgdot-rncan/eodms-rapi-orderdownload/wiki/Directly-Accessing-the-EODMS-REST-API#rapi---advanced-search) for more info).

If an **AOI file** is provided, the script will query the RAPI for any images, within a given collection or collections, which intersect the AOI.

If a **EODMS CSV file** is used, the script will extract the entries from the file and query the RAPI for the proper image information.

## Order

Once the RAPI returns search results, the script submits these images to the RAPI order service at https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/order (see [Wiki - Create/Send an Order](https://github.com/nrcan-eodms-sgdot-rncan/eodms-rapi-orderdownload/wiki/Directly-Accessing-the-EODMS-REST-API#createsend-an-order) for more info).

If a **maximum number of images** was set, only the first set of images up to that number will be ordered. If no limit was set, all images from the search result will be ordered.

If a **maximum number of order items per order** was specified, then each order will contain order items (images) up to this maximum. If no maximum was set, each order will contain 100 order items (this value is set by the EODMS).

## Download

Next, the script will download all the images as they become available for download.

The script continually checks the RAPI every so often for the status of the order items. The more order items you have in your cart, the longer each check will take.

Also, the items can take a while to become available so please be patient and let the script run until it has finished downloading the items. Once done, the script will either let you know the location of the images on your computer or it will let you know if and why the image downloads failed.
