# Order and Download a SAR Toolbox Request

> **NOTE**: Even though the eodms-cli has the option to submit SAR Toolbox requests, not all users have permission and will receive a validation error when submitting. Please contact the EODMS Team at eodms-sgdot@nrcan-rncan.gc.ca for more information.

> **NOTE**: Due to the number of entries for a SAR Toolbox request, there are no command-line options for submitting a request from scratch. Only prompts are available for creating a request. However, once the request has been created, there's an option to save the JSON request in a file. Then the flags `--st_request` or `-st` are used to specify the JSON file if the user needs to submit the request again.

## Step 1 - Start Script

Start the script by running ```python eodms_cli.py``` in a command-prompt or terminal (or ```python3 eodms_cli.py``` if you have multiple installs of Python).

> **NOTE**: If you would like to use a shapefile, install the **GDAL Python package** before running the script.

## Step 2 - Enter Username & Password

Enter your username and password when prompted. 

You will be asked if you wish to store the username and password for a future session. If you choose yes, you will not be prompted for credentials in any future sessions. All credentials are stored in the "[/~/.eodms/config.ini file](./Config-File#username)" (the password is encrypted). 

If you wish to replace the default username and password, use the `--configure` flag (see [Set Credentials](./Config-File#set-credentials)).

## Step 3 - Choose Process Option

When prompted ```What would you like to do?```, enter ```6```.

## Step 4 - Enter the Image(s) for the SAR Toolbox Request

Enter either a single or set of Record IDs. Start the list with the Collection Id followed by a colon and then a list of Record Ids separated by a vertical line.

Example: ```RCMImageProducts:7625368|25654750```

> **NOTE**: Before starting, use Process 1 without ordering to search for the images

## Step 5 - Enter Polarization

Set the polarization for the SAR Toolbox Request by entering the number from the list of polarizations. You can enter multiple polarizations by separating each number with a comma.

> **NOTE**: Default value is in blue.

> **NOTE**: Make sure the polarizations are available in the images or the request will fail.

## Step 6 - Enter the Category

You'll be asked to enter the Category or Categories for the request with a numbered list. You can enter multiple Categories by separating each number with a comma.

> **NOTE**: The Interferometry Category can only be used on its own. If it's used with another Category, the request will fail.

## Step 7 - Enter the Method

Next, you'll be prompted for the Method(s) for the request based on the Categories chosen in the previous step.

## Step 8 - Enter Remaining SAR Toolbox Options

When prompted, enter the remaining parameters for the SAR Toolbox request.

> **NOTE**: Default values are in blue.

After all the parameters have been entered for the Method, a list will appear with all the entered parameters.

## Step 9 - Enter Path of JSON File

Once all Categories have been entered, you'll be asked to enter the path (relative or absolute) for the JSON file to save the SAR Toolbox RAPI Request. If you don't want to save the JSON request, leave it blank and hit `enter`.

You can use the JSON file in a future command-line entry for easier SAR ordering:

```
python eodms_cli.py -prc order_st -st sar_request.json -pri low -s
```

You can create your own JSON request file from scratch. For more information, visit [SAR Toolbox Request](./SAR-Toolbox-Request) and [Method Parameters](./Method-Parameters).

## Step 10 - Enter the Priority Level

Finally, enter the Priority Level for the Order.

## Processing

### Generates JSON Request

The script will generate the SAR Toolbox JSON Request for the RAPI.

### Checks Image

The script then checks if the provided Record Ids exist using the RAPI.

### Order Submitted

Next, the order will be submitted to the RAPI.

Once the order has been submitted, the script will continue to run until the images are ready for downloading (or if they fail) or until you press **Ctrl-C**.

### Image(s) Download

Once the images are ready for download, they will be downloaded to the "downloads" folder in a folder with the date and time the script was started (ex: "20201215_165428"). The subfolder will be named with the SAR Toolbox Request UUID.
	
> **NOTE**: A different "downloads" folder can be set in the "[/~/.eodms/config.ini" file](Config-File).

### Results

When the script has finished all downloads, you can find a CSV file containing the information for the downloaded images. This CSV file can be used to download the images again (see [Process 5](Process-5)).

## Validation Errors/Common Issues

If the request fails validation, a 500 error will be returned from the RAPI. The RAPI does not return any information about the validation error.

Below is a list of possible causes of the validation failure. Also, see the [SAR Toolbox Request](./SAR-Toolbox-Request) and [Method Parameters](./Method-Parameters) for more information regarding the JSON request parameters.

If you still can't determine the cause of the validation failure, please contact the EODMS Support Team at eodms-sgdot@nrcan-rncan.gc.ca.

### Method Sequence

Some methods cannot be run before or after other methods:

|                          Current Method                         |                             The following methods cannot be run before the current method                              |                            The following methods cannot be run after the current method                                |
|-----------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| 102 - Complex to Detected                                       | 701, 702                                                                                                               | 102, 701, 702                                                                                                          |
| 104 - Incidence Angle Extraction                                | 701, 702                                                                                                               | 104, 701, 702                                                                                                          |
| 204 - Touzi-Lopes MMSE Filter                                   | 701, 702                                                                                                               | 701, 702                                                                                                               |
| 205 - Median (G)                                                | 701, 702                                                                                                               | 701, 702                                                                                                               |
| 206 - Enhanced Lee (G)                                          | 701, 702                                                                                                               | 701, 702                                                                                                               |
| 207 - Average Filter (G)                                        | 701, 702                                                                                                               | 701, 702                                                                                                               |
| 208 - Gamma MAP (G)                                             | 701, 702                                                                                                               | 701, 702                                                                                                               |
| 209 - Lee (G)                                                   | 701, 702                                                                                                               | 701, 702                                                                                                               |
| 301 - Rational Function                                         | 701, 702                                                                                                               | 204, 206, 208, 209, 301, 303, 501, 502, 503, 601, 602, 603, 604, 605, 606, 609, 614, 615, 701, 702                     |
| 303 - Mosaic                                                    | 701, 702                                                                                                               | 301, 303, 701, 702                                                                                                     |
| 501 - Convert to Sigma Nought                                   | 102, 104, 204, 205, 206, 207, 208, 209, 301, 303, 501, 502, 503, 601, 602, 603, 604, 605, 606, 609, 614, 615, 701, 702 | 701, 702                                                                                                               |
| 502 - Convert to Beta Nought                                    | 102, 104, 204, 205, 206, 207, 208, 209, 301, 303, 501, 502, 503, 601, 602, 603, 604, 605, 606, 609, 614, 615, 701, 702 | 701, 702                                                                                                               |
| 503 - Convert to Gamma Nought                                   | 102, 104, 204, 205, 206, 207, 208, 209, 301, 303, 501, 502, 503, 601, 602, 603, 604, 605, 606, 609, 614, 615, 701, 702 | 701, 702                                                                                                               |
| 601 - Pauli Decomposition                                       | 701, 702                                                                                                               | 601, 701, 702                                                                                                          |
| 602 - Freeman-Durden Decomposition                              | 701, 702                                                                                                               | 602, 701, 702                                                                                                          |
| 603 - Touzi Decomposition                                       | 701, 702                                                                                                               | 603, 701, 702                                                                                                          |
| 604 - Polarimetric Discriminators                               | 701, 702                                                                                                               | 604, 701, 702                                                                                                          |
| 605 - m-chi Decomposition                                       | 701, 702                                                                                                               | 605, 701, 702                                                                                                          |
| 606 - m-delta Decomposition                                     | 701, 702                                                                                                               | 606, 701, 702                                                                                                          |
| 609 - Compact Polarization to Circular Polarization to (RR, RL) | 701, 702                                                                                                               | 609, 701, 702                                                                                                          |
| 614 - Quad-Pol. to Compact-Pol. (RH, RV)                        | 701, 702                                                                                                               | 614, 701, 702                                                                                                          |
| 615 - Quad-Pol to Full Circular (RR, RL, LR, LL)                | 701, 702                                                                                                               | 615, 701, 702                                                                                                          |
| 701 - Ground deformation                                        | 102, 104, 204, 205, 206, 207, 208, 209, 301, 303, 501, 502, 503, 601, 602, 603, 604, 605, 606, 609, 614, 615, 702      | 102, 104, 204, 205, 206, 207, 208, 209, 301, 303, 501, 502, 503, 601, 602, 603, 604, 605, 606, 609, 614, 615, 701      |
| 702 - Very large ground deformation                             | 102, 104, 204, 205, 206, 207, 208, 209, 301, 303, 501, 502, 503, 601, 602, 603, 604, 605, 606, 609, 614, 615, 701      | 102, 104, 204, 205, 206, 207, 208, 209, 301, 303, 501, 502, 503, 601, 602, 603, 604, 605, 606, 609, 614, 615, 701      |

### Other Possible Errors

Below is a list of possible errors/issues which could fail validation:

<table>
  <tr>
    <th>Method</th>
    <th>Description</th>
  </tr>
  <tr>
    <td rowspan=8>Pre-Method</td>
    <td>All methods require at least one (1) polarization.</td>
  </tr>
  <tr>
    <td>The following product does not have the selected polarization(s). Choose a polarization that the image product contains.</td>
  </tr>
  <tr>
    <td>Either all selected polarization or a selection of individuel ones are allowed. All polarizations in the list cannot be used at once.</td>
  </tr>
  <tr>
    <td>NITF product format not currently supported yet by SAR Toolbox.</td>
  </tr>
  <tr>
    <td>The following product types are not supported by SAR Toolbox:<br>- for RCM: product type GCC and GCD<br>- for RADARSAT-2: product type SCF and SCS.</td>
  </tr>
  <tr>
    <td>The following RADARSAT-2 beams are not supported by SAR Toolbox:<br>- any ScanSARs, <br>- OSVN<br>- DVWF</td>
  </tr>
  <tr>
    <td>The number of product exceed the maximum allowed for InSAR request. Maximum is 30 products.</td>
  </tr>
  <tr>
    <td>The number of product exceed the maximum allowed for SAR Toolbox request. Maximum is 10 products.</td>
  </tr>
  <tr>
    <td>209 - Lee (G)</td>
    <td>Complex data type is not supported for this method. Conversion from complex to detected should be performed.</td>
  </tr>
  <tr>
    <td rowspan=10>303 - Mosaic</td>
    <td>Geocoded product is not supported by this method (RADARSAT-2: SSG, SPG ; RCM: GCC, GCD).</td>
  </tr>
  <tr>
    <td>Ortho-rectification support only detected product, therefore you must convert complex product to detected product (pixel-based).</td>
  </tr>
  <tr>
    <td>All products must overlap with at least 1 product.</td>
  </tr>
  <tr>
    <td>The selected UTM zone is too far from the UTM zone of the product.</td>
  </tr>
  <tr>
    <td>The maximum number of UTM zones allowed to be crossed for a mosaic is 2.</td>
  </tr>
  <tr>
    <td>At least 1 polarization must be common to all products with the mosaic method.</td>
  </tr>
  <tr>
    <td>Only common polarizations to all products can be selected for this method.</td>
  </tr>
  <tr>
    <td>The automated UTM zone selection could not find a UTM zone (NAD83) with standard EPSG (Southern hemisphere). Try to use the UTM WGS84 datum (auto) or an other projection.</td>
  </tr>
  <tr>
    <td>The selected DEM does not cover the full extent of your product(s).</td>
  </tr>
  <tr>
    <td>The capability to handle products that cross the meridian lines (prime and anti) is not currently supported, but will be in a near future.</td>
  </tr>
  <tr>
    <td rowspan=5>606 - m-delta Decomposition</td>
    <td>Complex data type required (RADARSAT-2: SLC; RCM: SLC).</td>
  </tr>
  <tr>
    <td>Compact polarization or Quad polarization required.</td>
  </tr>
  <tr>
    <td>This method requires to have at least Compact (CH+CV) or Quad-Polarization (HH+HV+VH+VV).  </td>
  </tr>
  <tr>
    <td>Quad-Pol product must be converted to circular transmit/received to be processed by this method. Make sure to use the "Quad-Pol to Compact-Pol. (RH, RV)" method prior the current method.</td>
  </tr>
  <tr>
    <td>All MLC polarizations (CH, CV, XC) must be selected for this method. Please choose All available when selecting the Polarization.</td>
  </tr>
  <tr>
    <td rowspan=7>609 - Compact Polarization to Circular Polarization to (RR, RL)</td>
    <td>Complex data type required (RADARSAT-2: SLC; RCM: SLC).</td>
  </tr>
  <tr>
    <td>Compact polarization or Quad polarization required. Following product(s) do not meet requirements of the selected method.</td>
  </tr>
  <tr>
    <td>This method requires to have at least CP (CH+CV) Polarization.</td>
  </tr>
  <tr>
    <td>Quad-Pol product must be converted to circular transmit/received to be processed by this method. Make sure to use the "Quad-Pol to Compact-Pol. (RH, RV)" method prior the current method.</td>
  </tr>
  <tr>
    <td>MLC data type is not compatible with this method.</td>
  </tr>
  <tr>
    <td>MLC data type is not compatible with complex outputs for this method.</td>
  </tr>
  <tr>
    <td>All MLC polarizations (CH, CV, XC) must be selected for this method. Please choose All available when selecting the Polarization.</td>
  </tr>
  <tr>
    <td rowspan=3>615 - Quad-Pol to Full Circular (RR, RL, LR, LL)</td>
    <td>Complex data type required (RADARSAT-2: SLC; RCM: SLC).</td>
  </tr>
  <tr>
    <td>This method requires to have at least Quad-Polarization (HH+HV+VH+VV).</td>
  </tr>
  <tr>
    <td>Quad-polarization required.</td>
  </tr>
  <tr>
    <td rowspan=16>701 - Ground deformation</td>
    <td>This method cannot be run with any other method.</td>
  </tr>
  <tr>
    <td>Complex data type required (RADARSAT-2: SLC; RCM: SLC).</td>
  </tr>
  <tr>
    <td>All products must be of the same product type to be valid InSAR pairs.</td>
  </tr>
  <tr>
    <td>All products must share the same beam mode to be valid InSAR pairs.</td>
  </tr>
  <tr>
    <td>All products of same acquisition date must have overlap region between frames.</td>
  </tr>
  <tr>
    <td>All products must be from the same satellite to be valid InSAR pairs.</td>
  </tr>
  <tr>
    <td>All products must have the same relative orbit to be valid InSAR pairs.</td>
  </tr>
  <tr>
    <td>All products must be from at least 2 acquisition dates to be valid InSAR pairs.</td>
  </tr>
  <tr>
    <td>Products between acquisition dates must overlap.</td>
  </tr>
  <tr>
    <td>All products must have the same orbit direction to be valid InSAR pairs.</td>
  </tr>
  <tr>
    <td>All products must be from the same antenna pointing direction to be valid InSAR pairs.</td>
  </tr>
  <tr>
    <td>All products of same acquisition date must have overlap region between frames.</td>
  </tr>
  <tr>
    <td>All products must share the same look-up table to be valid InSAR pairs.</td>
  </tr>
  <tr>
    <td>Only a single polarization (HH or HV or VV or VH or CH or CV) can be selected for this method.</td>
  </tr>
  <tr>
    <td>The selected DEM does not cover the full extent of your product(s). Please select another DEM.</td>
  </tr>
  <tr>
    <td>MLC data type is not compatible with this method.</td>
  </tr>
  <tr>
    <td rowspan=17>702 - Very large ground deformation</td>
    <td>This method cannot be run with any other method.</td>
  </tr>
  <tr>
    <td>Complex data type required (RADARSAT-2: SLC; RCM: SLC).</td>
  </tr>
  <tr>
    <td>All products must be of the same product type to be valid InSAR pairs.</td>
  </tr>
  <tr>
    <td>All products must share the same beam mode to be valid InSAR pairs.</td>
  </tr>
  <tr>
    <td>All products of same acquisition date must have overlap region between frames.</td>
  </tr>
  <tr>
    <td>All products must be from the same satellite to be valid InSAR pairs.</td>
  </tr>
  <tr>
    <td>All products must have the same relative orbit to be valid InSAR pairs.</td>
  </tr>
  <tr>
    <td>All products must be from at least 2 acquisition dates to be valid InSAR pairs.</td>
  </tr>
  <tr>
    <td>Products between acquisition dates must overlap.</td>
  </tr>
  <tr>
    <td>All products must have the same orbit direction to be valid InSAR pairs.</td>
  </tr>
  <tr>
    <td>All products must be from the same antenna pointing direction to be valid InSAR pairs.</td>
  </tr>
  <tr>
    <td>All products of same acquisition date must have overlap region between frames.</td>
  </tr>
  <tr>
    <td>All products must share the same look-up table to be valid InSAR pairs.</td>
  </tr>
  <tr>
    <td>Only a single polarization (HH or HV or VV or VH or CH or CV) can be selected for this method.</td>
  </tr>
  <tr>
    <td>The selected DEM does not cover the full extent of your product(s).</td>
  </tr>
  <tr>
    <td>MLC data type is not compatible with this method.</td>
  </tr>
</table>