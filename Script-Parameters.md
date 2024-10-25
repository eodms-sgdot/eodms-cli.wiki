The script can be run on its own or with a batch file containing specific parameters. Any parameters you do not specify will be prompted during the script.

Here is a quick list of parameters for the script:

<table>
	<tr>
		<td style="text-align: center;">
			<b>Parameter</b>
		</td>
		<td style="text-align: center;">
			<b>Flags&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b>
		</td>
		<td style="text-align: center;">
			<b>Process</b>
		</td>
                <td style="text-align: center;">
			<b>Required/Optional</b>
		</td>
		<td style="text-align: center;">
			<b>Description</b>
		</td>
	</tr>
        <tr>
		<td><a href="#configure">Configure</a></td>
		<td><code>--configure</code></td>
		<td>N/A</td>
                <td>N/A</td>
		<td>The parameter is run by itself to prompt the user to update options in the /~/.eodms/config.ini file.</td>
	</tr>
	<tr>
		<td><a href="#username--password">Username</a></td>
		<td><code>-u --username</code></td>
		<td>All</td>
                <td>Required</td>
		<td>The username of the EODMS account used for authentication. User will not be prompted if username in config.ini.</td>
	</tr>
	<tr>
		<td><a href="#username--password">Password</a></td>
		<td><code>-p --password</code></td>
		<td>All</td>
                <td>Required</td>
		<td>The password of the EODMS account used for authentication. User will not be prompted if username in config.ini.</td>
	</tr>
	<tr>
		<td><a href="#collections">Collections</a></td>
		<td><code>-c --collections</code></td>
		<td><a href="Process-1">1</a>, <a href="Process-4">4</a></td>
                <td>Required</td>
		<td>The collection of the images being ordered (required).</td>
	</tr>
	<tr>
		<td><a href="#process">Process</a></td>
		<td><code>-r -prc --process</code></td>
		<td>All</td>
                <td>Optional (default: full)</td>
		<td>The type of process to run.</td>
	</tr>
        <tr>
		<td><a href="#input-file">Input File</a></td>
		<td><code>-i --input_val</code></td>
		<td>1-4</td>
                <td>Optional (default: None)</td>
		<td>The input file, either a geospatial file or a CSV file.</td>
	</tr>
	<tr>
		<td><a href="#filters">Filters</a></td>
		<td><code>-f --filters</code></td>
		<td><a href="Process-1">1</a>, <a href="Process-4">4</a></td>
                <td>Optional (default: None)</td>
		<td>Used to set available filters to narrow image search results for ordering/downloading.</td>
	</tr>
	<tr>
		<td><a href="#date-range">Date Range</a></td>
		<td><code>-d --dates</code></td>
		<td><a href="Process-1">1</a>, <a href="Process-4">4</a></td>
                <td>Optional (default: None)</td>
		<td>The date range for the query.</td>
	</tr>
	<tr>
		<td><a href="#maximums">Maximums</a></td>
		<td><code>-m -max --maximum</code></td>
		<td><a href="Process-1">1</a>, <a href="Process-2">2</a></td>
                <td>Optional (default: None)</td>
		<td>The maximum number of images to order and download and the maximum number of images per order.</td>
	</tr>
	<tr>
		<td><a href="#priority-level">Priority Level</a></td>
		<td><code>-l -pri --priority</code></td>
		<td><a href="Process-1">1</a>, <a href="Process-2">2</a>, <a href="Process-3">3</a>, <a href="Process-5">5</a></td>
                <td>Optional (default: Medium)</td>
		<td>The priority level for the orders.</td>
	</tr>
	<tr>
		<td><a href="#output-geospatial-file">Output Geospatial File</a></td>
		<td><code>-o --output</code></td>
		<td>All</td>
                <td>Optional (default: None)</td>
		<td>The output file path containing the results in a geospatial format.</td>
	</tr>
	<tr>
		<td><a href="#aws">AWS</a></td>
		<td><code>-a --aws</code></td>
		<td><a href="Process-1">1</a>, <a href="Process-2">2</a>, <a href="Process-3">3</a>, <a href="Process-5">5</a></td>
                <td>Optional (default: False)</td>
		<td>Determines whether to download from the Radarsat-1 Open Data Registry on AWS (only applies to Radarsat-1 imagery).</td>
	</tr>
        <tr>
		<td><a href="#overlap">Percentage Overlap</a></td>
		<td><code>-ov --overlap</code></td>
		<td><a href="Process-1">1</a>, <a href="Process-4">4</a>, <a href="Process-5">5</a></td>
                <td>Optional (default: None)</td>
		<td>The minimum percentage of overlap between the AOI and images (if no AOI specified, this parameter is ignored).</td>
	</tr>
        <tr>
		<td><a href="#order-items">Order Items</a></td>
		<td><code>-oid --orderitems</code></td>
		<td><a href="Process-4">4</a></td>
                <td>Optional (default: None)</td>
		<td>A set of Order IDs and/or Order Item IDs.</td>
	</tr>
        <tr>
		<td><a href="#no-ordering">No Ordering</a></td>
		<td><code>-nord --no_order</code></td>
		<td><a href="Process-1">1</a>, <a href="Process-2">2</a>, <a href="Process-3">3</a></td>
                <td>Optional (default: False)</td>
		<td>Determines whether ordering and downloading should occur or not.</td>
	</tr>
	<tr>
		<td><a href="#downloads">Downloads</a></td>
		<td><code>-dn --downloads</code></td>
		<td>All</td>
                <td>Optional (default: False)</td>
		<td>Sets process to silent which suppresses all questions.</td>
	</tr>
	<tr>
		<td><a href="#st-request">SAR Toolbox JSON Request File</a></td>
		<td><code>-st --st_request</code></td>
		<td>All</td>
                <td>Optional (default: None)</td>
		<td>The path of a file containing the JSON request for a SAR Toolbox order.</td>
	</tr>
	<tr>
		<td><a href="#silent">Silent</a></td>
		<td><code>-s --silent</code></td>
		<td>All</td>
                <td>Optional (default: False)</td>
		<td>Sets process to silent which suppresses all questions.</td>
	</tr>
	<tr>
		<td><a href="#version">Version</a></td>
		<td><code>-v --version</code></td>
		<td>N/A</td>
                <td>Optional</td>
		<td>Prints the version of the script.</td>
	</tr>
	<tr>
		<td><a href="#help">Help</a></td>
		<td><code>-h --help</code></td>
		<td>N/A</td>
                <td>Optional</td>
		<td>Shows help for the eodms_orderdownload script.</td>
	</tr>
</table>

## Configure

This parameter is run by itself to prompt the user to update options in the [/~/.eodms/config.ini]() file.

## Username & Password

The username & password from an EODMS account.

### Syntax example 

```-u eodms_username -p eodms_password```

> **NOTE**: Using either of these parameters will bypass the "username" and "password" values in the [/~/.eodms/config.ini file](Config).

## Process

The process which the script will run. The options are:

| Process                  | Description                                                                                                                        |
|--------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| ```full```               | Process 1 - Search, order & download images using an AOI.                                                                          |
| ```order_csv```          | Process 2 - Order & download images using EODMS UI search results (CSV file).                                                      |
| ```record_id```          | Process 3 - Orders and downloads a specified image or a list of specified images using the Record Ids.                             |
| ```download_available``` | Process 4 - Downloads order items with status AVAILABLE_FOR_DOWNLOAD.                                                              |
| ```download_results```   | Process 5 - Download existing orders using a CSV file from a previous order/download process (files found under "results" folder). |
| ```order_st```           | Process 6 - Order and download SAR Toolbox image.                                                                                  |

### Syntax example 

```-prc download_results```

## Input File

The input file with either an relative or absolute path.

| Process | Input Description                                                                                                                                | Examples                                                                      |
|---------|--------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| 1       | Input can be:<br>- An AOI, either a GML, KML, GeoJSON or Shapefile (GDAL Python package required to use a Shapefile).<br>- A WKT feature string. | `-i /opt/eodms-cli/aoi.geojson`<br>`-i "POLYGON ((-76.35 44.96, -75.25 44.96, -75.25 45.84, -76.35 45.84, -76.35 44.96))"` |
| 2       | A CSV file from the EODMS UI.                                                                                                                    | `-i /opt/eodms-cli/eodms_ui_res.csv`                                          |
| 3       | A single or set of Record IDs. Include the Collection ID at the start of IDs separated by a pipe. Separate collection's Ids with a comma.        | `-i "RCMImageProducts:7625368\|25654750,NAPL:3736869"`                        |
| 4       | N/A
| 5       | A CSV results file from a previous session of this script.                                                                                       | `-i /opt/eodms-cli/results/20241001_134424_Results.csv`                       |
| 6       | A set of Record Ids or Order Keys starting with the Collection Id.                                                                               | `-i "RCMImageProducts:8538795\|8526252`<br>`-i "RCMImageProducts:RCM2_OK1373330_PK1530425_1_16M12_20210326_111202_HH_HV_GRD\|RCM2_OK1373330_PK1524695_1_16M17_20210321_225956_HH_HV_GRD"` |

## Collections

The collection of the images being ordered.

- Separate multiple collections with a comma.
- Use either the collection title, ID or part of the ID
  Examples for RCM:
  Collection Name: "RCM Image Products",
  Collection ID: RCMImageProducts or
  Part of ID:RCM (make sure you use a part of the ID that is unique to the collection)
- If you use the collection title, surround the title with double-quotes (ex: "RCM Image Products","RADARSAT-1 Open Data Products")
- For a list of available collections for your account, go to https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/collections.

### Syntax example

```-c "RCMImageProducts","RADARSAT-1 Open Data Products"```

## Filters

Filters (also known as [Data Options](https://wiki.gccollab.ca/EODMS_How-To_Guide#How_do_I_narrow_my_search_by_time,_dataset,_and_data_options?) in the [EODMS UI](https://www.eodms-sgdot.nrcan-rncan.gc.ca/index-en.html)) are used to narrow your image search results.

The proper format for each filter is:

```[<collection_id>.]<field_id><operator><value>[|<value>]```

where: 

<table>
	<tr>
		<td><code>&lt;collection_id&gt;</code></td>
		<td>
			The collection ID (not name/title) for one of the collections specified with the <code>collections</code> parameter mentioned above. (For RCM Images, you can use <code>RCM</code> instead of <code>RCMImageProducts</code>.)<br>
			You don't need to specify the collection ID if you're entering filters in the command-prompt or if you only specify one collection in a command-line syntax.
		</td>
	</tr>
	<tr>
		<td><code>&lt;field_id&gt;</code></td>
		<td>
			The field ID for the filter entry. See below for a <a href="#list-of-fields">list of available fields</a> for select collections.
		</td>
	</tr>
	<tr>
		<td><code>&lt;operator&gt;</code></td>
		<td>
			The operator can be the following:
			<code>=</code>, 
			<code><></code>, 
			<code><</code>, 
			<code><=</code>, 
			<code>></code>, 
			<code>>=</code>, 
			<code>LIKE</code>, 
			<code>STARTS WITH</code>, 
			<code>ENDS WITH</code>
		</td>
	</tr>
	<tr>
		<td><code>&lt;value&gt;</code></td>
		<td>
			The value used to filter the search results. You can specify multiple values with each value separated with a vertical line <code>|</code>.<br><br>
			The following wildcards can be used in filters:
			<table>
				<tr>
					<td style="text-align: center;">
						<b>Symbol</b>
					</td>
					<td style="text-align: center;">
						<b>Description</b>
					</td>
					<td style="text-align: center;">
						<b>Example</b>
					</td>
				</tr>
				<tr>
					<td><code>%</code></td>
					<td>Represents zero or more characters</td>
					<td><code>ha%</code> finds ha, has, had, have, etc.</td>
				</tr>
			    <tr>
					<td><code>_</code></td>
					<td>Represents a single character</td>
					<td><code>s_t</code> finds sat and sit</td>
				</tr>
			</table>
		</td>
	</tr>
</table>

When entering multiple filters, separate each filter entry with a comma. Also when entering filters in the command-line, surround them with double-quotes.

When prompted in the script for filters, you can enter "? \<field_id\>" to see a list of choices for the particular filter. For example, to see the available choices for the 'LUT_Applied' for RCM, enter ```? lut_applied``` when prompted for filters.

### Syntax Examples

For a single collection:

```-f "BEAM_MNEMONIC=16M11|16M13,INCIDENCE_ANGLE>=43"```

For 2 collections, RCM and Radarsat-1: 

```-f "RCM.BEAM_MNEMONIC=16M11|16M13,RCM.INCIDENCE_ANGLE=43,Radarsat1.BEAM_MNEMONIC=EH1"```

### List of Fields

RCM Image Products

| Filter Name               | Filter ID                 | Examples                                        |
|---------------------------|---------------------------|-------------------------------------------------|
| Orbit Direction           | ORBIT_DIRECTION           | ```[RCM.]ORBIT_DIRECTION=Descending```          |
| Incidence Angle           | INCIDENCE_ANGLE           | NOTE: The Incidence Angle can be a single value or a range separated with a dash.<br>```[RCM.]INCIDENCE_ANGLE=35-43``` |
| Beam Mnemonic             | BEAM_MNEMONIC             | ```[RCM.]BEAM_MNEMONIC=16M11```                 |
| Beam Mode Qualifier       | BEAM_MODE_QUALIFIER       | ```[RCM.]BEAM_MODE_QUALIFIER=Calibration```     | 
| Downlink segment ID       | DOWNLINK_SEGMENT_ID       | ```[RCM.]DOWNLINK_SEGMENT_ID=1737972_1806750``` |
| LUT Applied               | LUT_Applied               | ```[RCM.]LUT_Applied=Unity-sigma```             |
| Open Data                 | OPEN_DATA                 | ```[RCM.]OPEN_DATA=false```                     |
| Polarization              | POLARIZATION              | ```[RCM.]POLARIZATION=HH```                     |
| Product Format            | PRODUCT_FORMAT            | ```[RCM.]PRODUCT_FORMAT=NITF21```               |
| Product Type              | PRODUCT_TYPE              | ```[RCM.]PRODUCT_TYPE=GRD```                    |
| Relative Orbit            | RELATIVE_ORBIT            | ```[RCM.]RELATIVE_ORBIT=14```                   |
| Within Orbital Tube       | WITHIN_ORBIT_TUBE         | ```[RCM.]WITHIN_ORBIT_TUBE=true```              |
| Order Key                 | ORDER_KEY                 | ```[RCM.]ORDER_KEY=RCM1_OK1363978_PK1471707_1_SC50MB_20210126_210951_HH_HV_GRD``` |
| Sequence Id               | SEQUENCE_ID               | ```[RCM.]SEQUENCE_ID=8092382```                 |
| Special Handling Required | SPECIAL_HANDLING_REQUIRED | ```[RCM.]SPECIAL_HANDLING_REQUIRED=true```      |

Radarsat-1

| Filter Name     | Filter ID       | Examples                                     |
|-----------------|-----------------|----------------------------------------------|
| Orbit Direction | ORBIT_DIRECTION | ```[Radarsat1.]ORBIT_DIRECTION=Descending``` |
| Pixel Spacing   | PIXEL_SPACING   | NOTE: The Pixel Spacing can be a single value or a range separated with a dash.<br>```[Radarsat1.]PIXEL_SPACING=10-20```         |
| Incidence Angle | INCIDENCE_ANGLE | NOTE: The Incidence Angle can be a single value or a range separated with a dash.<br>```[Radarsat1.]INCIDENCE_ANGLE=35-43```      |
| Beam Mnemonic   | BEAM_MNEMONIC   | ```[Radarsat1.]BEAM_MNEMONIC=EH6```          |
| Orbit           | ORBIT           | NOTE: The Orbit can be a single value or a range separated with a dash.<br>```[Radarsat1.]ORBIT=90522.0```              |

Radarsat-2

| Filter Name           | Filter ID             | Examples                                     |
|-----------------------|-----------------------|----------------------------------------------|
| Orbit Direction       | ORBIT_DIRECTION       | ```[Radarsat2.]ORBIT_DIRECTION=Descending``` |
| Pixel Spacing         | PIXEL_SPACING         | NOTE: The Pixel Spacing can be a single value or a range separated with a dash.<br>```[Radarsat2.]PIXEL_SPACING=50```           |
| Incidence Angle       | INCIDENCE_ANGLE       | NOTE: The Incidence Angle can be a single value or a range separated with a dash.<br>```[Radarsat2.]INCIDENCE_ANGLE=35-43```      |
| Sequence Id           | SEQUENCE_ID           | ```[Radarsat2.]SEQUENCE_ID=8023166```        |
| Beam Mnemonic         | BEAM_MNEMONIC         | ```[Radarsat2.]BEAM_MNEMONIC=DVWF```         |
| Look Direction        | LOOK_DIRECTION        | ```[Radarsat2.]LOOK_DIRECTION=Right```       |
| Transmit Polarization | TRANSMIT_POLARIZATION | ```[Radarsat2.]TRANSMIT_POLARIZATION=H```    |
| Receive Polarization  | RECEIVE_POLARIZATION  | ```[Radarsat2.]RECEIVE_POLARIZATION=H```     |
| Image Identification  | IMAGE_ID              | ```[Radarsat2.]IMAGE_ID=869600```            |
| Relative Orbit        | RELATIVE_ORBIT        | ```[Radarsat2.]RELATIVE_ORBIT=219```         |
| Order Key             | ORDER_KEY             | ```[Radarsat2.]ORDER_KEY=RS2_OK125836_IK869600_PEK017325182_DVWF_20210101_214521_HH_SCS``` |

National Air Photo Library

| Filter Name  | Filter ID    | Examples                        |
|--------------|--------------|---------------------------------|
| Colour       | COLOUR       | ```[NAPL.]COLOUR=Black&White``` |
| Scale        | SCALE        | NOTE: The Scale can be a single value or a range separated with a dash.<br>```[NAPL.]SCALE=5000-15000``` |
| Roll         | ROLL         | ```[NAPL.]ROLL=A28554```        |
| Photo Number | PHOTO_NUMBER | ```[NAPL.]PHOTO_NUMBER=0028```  |

## Date Range

The date range can either be a range or a statement representing a range from the current time.<br>

For a time statement, you can use <code>hour(s)</code>, <code>day(s)</code>, <code>week(s)</code>, <code>month(s)</code> and <code>year(s)</code> (ex: <code>6 days</code> will return results for the last 6 days.)<br>

For a date range, the format is YYYYMMDD and separated by a dash (ex: <code>20201019-20201119</code>). You can have multiple date ranges separated by a comma (ex: <code>20200601-20200701,20201013-20201113</code>).

### Syntax example 

```-d "24 hours",20201019-20201119```

## Maximums

The maximum number of images to order and download and the maximum number of images per order

The two maximums are separated by a colon (\<total_orders\>:\<total_images_per_order\>).

### Syntax Examples

```-max 20:10```: 

- The total number of images that will be ordered overall is 20. These 20 images will be divided into 2 orders containing 10 items each.

```-max 150```:

- Only 150 images will be ordered. The maximum number of items per order will be 100 as this is maximum set by the EODMS (so 2 orders will be submitted).

```-max :5```:

- No limit on orders will be set. Each order will be limited to 5 images.

## Output Geospatial File

The output geospatial file parameter can either be:

- A path which will contain the results of the search in a geospatial format. Can be a relative path or an absolute path.
- The file type, either ```geojson```, ```kml```, ```gml``` or ```shp```. The output file will be saved to the same location in the current folder in format ```<date>_outlines.<type>```.

### Syntax Examples

```-o map_results.geojson```

```-o kml```

## Priority Level

The priority level of the orders. Can either be 'Low', 'Medium', 'High' or 'Urgent'. The default is 'Medium'.

### Syntax Example

```-pri low```

## AWS

Determines whether to download from the Radarsat-1 Open Data Registry on AWS (only applies to Radarsat-1 imagery).

## Overlap

The minimum percentage of overlap between AOI and images (if no AOI specified, this parameter is ignored).

### Syntax Example

```-ov 30```

## Order Items

a set of Order IDs and/or Order Item IDs. This only applies to Process 4.

### Syntax Example

```-oid "order:151873,151872|item:1706113,1706111"```

## No Ordering

Determines whether ordering and downloading should occur or not.

## Downloads

The path where the images will be downloaded. This will override the downloads parameter in the configuration file.

```-dn /opt/downloads```

## SAR Toolbox Request JSON File

For Process 6, the path where the JSON request output will be saved.

```-st /opt/my_request.json```

## Silent

Sets process to silent which suppresses all questions. 

## Version

Prints the version of the script.

## Help

```
Usage: eodms_cli.py [OPTIONS]

  Search & Order EODMS products.

Options:
  --configure TEXT           Runs the configuration setup allowing the user to
                             enter configuration values.
  -u, --username TEXT        The username of the EODMS account used for
                             authentication.
  -p, --password TEXT        The password of the EODMS account used for
                             authentication.
  -prc, -r, --process TEXT   The type of process to run from this list of
                             options: - full: {'name': 'Search, order and/or
                             download', 'desc': 'Search, order and/or download
                             images using an AOI and/or filters'} - order_csv:
                             {'name': 'EODMS UI Ordering', 'desc': 'Order &
                             download images using EODMS UI search results
                             (CSV file)'} - record_id: {'name': 'Record IDs',
                             'desc': 'Order and download a single or set of
                             images using Record IDs'} - download_available:
                             {'name': 'Download Available Order Items',
                             'desc': 'Downloads order items with status
                             AVAILABLE_FOR_DOWNLOAD'} - download_results:
                             {'name': 'Download EODMS-CLI Results', 'desc':
                             'Download existing orders using a CSV file from a
                             previous order/download process (files found
                             under "results" folder)'}
  -i, --input_val TEXT       An input file (can either be an AOI, a CSV file
                             exported from the EODMS UI), a WKT feature or a
                             set of Record IDs. Valid AOI formats are GeoJSON,
                             KML or Shapefile (Shapefile requires the GDAL
                             Python package).
  -c, --collections TEXT     The collection of the images being ordered
                             (separate multiple collections with a comma).
  -f, --filters TEXT         A list of filters for a specific collection.
  -d, --dates TEXT           The date ranges for the search.
  -max, -m, --maximum TEXT   For Process 1 & 2, the maximum number of images
                             to order and download and the maximum number of
                             images per order, separated by a colon. For
                             Process 4, a single value to specify the maximum
                             number of images with status
                             AVAILABLE_FOR_DOWNLOAD to download.
  -pri, -l, --priority TEXT  The priority level of the order. One of "Low",
                             "Medium", "High" or "Urgent" (default "Medium").
  -o, --output TEXT          The output file path containing the results in a
                             geospatial format. The output parameter can be: -
                             None (empty): No output will be created (a
                             results CSV file will still be     created in the
                             'results' folder) - GeoJSON: The output will be
                             in the GeoJSON format     (use extension .geojson
                             or .json) - KML: The output will be in KML format
                             (use extension .kml) (requires GDAL
                             Python package) - GML: The output will be in GML
                             format (use extension .gml) (requires GDAL
                             Python package) - Shapefile: The output will be
                             ESRI Shapefile (requires GDAL Python package)
                             (use extension .shp)
  -a, --aws                  Determines whether to download from AWS (only
                             applies to Radarsat-1 imagery).
  -ov, --overlap TEXT        The minimum percentage of overlap between AOI and
                             images (if no AOI specified, this parameter is
                             ignored).
  -oid, --orderitems TEXT    For Process 4, a set of Order IDs and/or Order
                             Item IDs. This example specifies Order IDs and
                             Order Item IDs:
                             'order:151873,151872|item:1706113,1706111'
  -nord, --no_order          If set, no ordering and downloading will occur.
  -dn, --downloads TEXT      The path where the images will be downloaded.
                             Overrides the downloads parameter in the
                             configuration file.
  -st, --st_request TEXT     The path of a file containing the JSON request
                             for a SAR Toolbox order.
  -s, --silent               Sets process to silent which suppresses all
                             questions.
  -v, --version              Prints the version of the script.
  -h, --help                 Show this message and exit.
```

## Syntax Examples

### Order & download images using an AOI (Process 1)

<pre><code>python eodms_cli.py -i "C:\TEMP\aoi.geojson"</code></pre>

### Order & download images using an EODMS search results CSV file (Option 2)

<pre><code>python eodms_cli.py -i "C:\TEMP\Results.csv" -prc order_csv</code></pre>

### Order & download RCM images within date range

<pre><code>python eodms_cli.py -i "C:\TEMP\aoi.geojson" -d 20201019-20201119 -c RCM</code></pre>

### Order & download only 2 images from search with priority level 'low' in silent mode

<pre><code>python eodms_cli.py -u user -p passwrd -i "C:\TEMP\aoi.geojson" -max 2 -pri low -s</code></pre>

### Order & download only 5 images with maximum number of images per order at 2

<pre><code>python eodms_cli.py -i "C:\TEMP\aoi.geojson" -max 5:2</code></pre>

### Download existing orders using CSV from a previous session in silent mode

<pre><code>python eodms_cli.py -u user -p passwrd -i "C:\eodms-cli\results\20201214_155904_Results.csv" -prc download_results -s</code></pre>

### Search for images acquired in the last 24 hours and save results to geospatial file

<pre><code>python eodms_cli.py -c "RCM Image Products" -d "24 hours" -i C:\TEMP\aoi.geojson -nord -o C:\TEMP\results.geojson -s</code></pre>

### Search for RCM images with incidence angles less than or equal to 20 and Radarsat-1 images with no filters

<pre><code>python eodms_cli.py -c "RCM Image Products","Radarsat1" -i C:\TEMP\aoi.geojson -f "RCM.INCIDENCE_ANGLE<=20" -nord -s</code></pre>

### Search for RCM images with Order Keys containing OK number 1352580

<pre><code>python eodms_cli.py -c "RCM Image Products" -i C:\TEMP\aoi.geojson -f "ORDER_KEY LIKE %1352580%" -nord -s</code></pre>
