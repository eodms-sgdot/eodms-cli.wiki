> **_NOTE:_**  For parameters with `on`/`off` values, no entry is needed for `off`.

> **_NOTE:_**  All values must be entered as strings.

## All Methods

All methods must have the following parameters:

| Parameter   | Description                                                             |
|-------------|-------------------------------------------------------------------------|
| `Category`  | The parent Category Id for the method.                                  |
| `Method`    | The Method Id.                                                          |
| `LabelName` | The label name for the Method (can be any value but must be unique). |

Every method (except 701 and 702) has the following parameters:

| Parameter           | Required                         | Description                                   | Value      |
|---------------------|----------------------------------|-----------------------------------------------|------------|
| `DeliverOutputFile` | No                               | Determines whether to deliver an output file. | `on`/`off` |
| `SaveOutputFormat`  | Yes if using `DeliverOutputFile` | An integer representing a parameter Id        | The following integers are valid:<br>`1` - GeoTIFF |

## Category 100 - Utilities

### Method 102 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999089" target="_blank">Complex to Detected</a>

No additional parameters for this method.

### Method 104 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999090" target="_blank">Incidence Angle Extraction</a>

**Output Layer Options**:

| Parameter     | Required | Description                                                                  | Value      |
|---------------|----------|------------------------------------------------------------------------------|------------|
| `Product-102` | No       | Incidence Angle (XML format):<br>The incidence angle information is represented in a vector format with a unique value for every pixel in range direction. | `on`/`off` |
| `Product-103` | No       | Incidence Angle (raster format):<br>The incidence angle information is represented in a raster format with a unique value for every pixel in range direction and repeated for every line in the image.<br>The output consists of floating point numbers. | `on`/`off` |

## Category 200 - Filters

### Method 204 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999086" target="_blank">Touzi-Lopes MMSE Filter</a>

| Parameter                   | Required | Description                                                                                                                                                        | Value                                                                                    |
|-----------------------------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| `FilterSizeX`               | Yes      | Number of pixels of the moving window.                                                                                                                             | An integer value that must be odd and between 1 to 21.                                   |
| `FilterSizeY`               | Yes      | Number of lines of the moving window.                                                                                                                              | An integer value that must be odd and between 1 to 21.                                   |
| `Curve_detection_threshold` | Yes      | Defines if a given pixel is part of a curved feature. A higher value reduces image smoothing but enhances the preservation of linear and curved features.          | A float value between 0 and 10 must be entered; 0.5 will be adequate in for most images. |
| `Edge_detection_threshold`  | Yes      | Defines if a given pixel is part of an edge feature. A higher value reduces image smoothing but enhances the preservation of edge features.                        | A float value between 0 and 10 must be entered; 0.5 will be adequate in for most images. |
| `Gradient_threshold`        | Yes      | Defines the variation permitted for successive windows for defining the maximum isotropic area. If a low value is entered, the size of isotropic areas is reduced. | A float value between 0 and 10 must be entered; 0.1 will be adequate for most images.    |

### Method 205 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999087" target="_blank">Median (G)</a>

| Parameter     | Required | Description                            | Value                                                  |
|---------------|----------|----------------------------------------|--------------------------------------------------------|
| `FilterSizeX` | Yes      | Number of pixels of the moving window. | An integer value that must be odd and between 1 to 21. |
| `FilterSizeY` | Yes      | Number of lines of the moving window.  | An integer value that must be odd and between 1 to 21. |

### Method 206 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999083" target="_blank">Enhanced Lee (G)</a>

| Parameter               | Required | Description                                                                                                                                                  | Value                                                  |
|-------------------------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| `FilterSizeX`           | Yes      | Number of pixels of the moving window.                                                                                                                       | An integer value that must be odd and between 1 to 21. |
| `FilterSizeY`           | Yes      | Number of lines of the moving window.                                                                                                                        | An integer value that must be odd and between 1 to 21. |
| `Dampening_coefficient` | Yes      | Defines the degree of the exponential damping. A higher value increases the degree of damping and so reduces image smoothing but enhances edge preservation. | A float value between 0 and 1 can be entered.          |

### Method 207 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999082" target="_blank">Average Filter (G)</a>

| Parameter       | Required | Description                                                                                              | Value                                                  |
|-----------------|----------|----------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| `FilterSizeX`   | Yes      | Number of pixels of the moving window.                                                                   | An integer value that must be odd and between 1 to 21. |
| `FilterSizeY`   | Yes      | Number of lines of the moving window.                                                                    | An integer value that must be odd and between 1 to 21. |
| `WeightingType` | Yes      | Preferred weighting function; this function controls the level of spatial detail that will be preserved. | The following integers are valid:<br>`0` - Constant<br>`1` - Linear<br>`2` - Gaussian |

### Method 208 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999084" target="_blank">Gamma MAP (G)</a>

| Parameter     | Required | Description                            | Value                                                  |
|---------------|----------|----------------------------------------|--------------------------------------------------------|
| `FilterSizeX` | Yes      | Number of pixels of the moving window. | An integer value that must be odd and between 1 to 21. |
| `FilterSizeY` | Yes      | Number of lines of the moving window.  | An integer value that must be odd and between 1 to 21. |

### Method 209 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999085" target="_blank">Lee (G)</a>

| Parameter     | Required | Description                            | Value                                                  |
|---------------|----------|----------------------------------------|--------------------------------------------------------|
| `FilterSizeX` | Yes      | Number of pixels of the moving window. | An integer value that must be odd and between 1 to 21. |
| `FilterSizeY` | Yes      | Number of lines of the moving window.  | An integer value that must be odd and between 1 to 21. |

## Category 300 - Ortho-rectification and Mosaic

### Method 301 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999078" target="_blank">Rational Function</a>

| Parameter                | Required | Description                                                                | Value                                                                                             |
|--------------------------|----------|----------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| `ImgResampling`          | Yes      | Specify the resampling method to be applied to the image.                  | The following integers are valid:<br>`1` - Nearest Neighbour<br>`2` - Bi-cubic<br>`3` - Bi-linear |
| `OutputPixSpacingMeters` | Yes      | Specify a value for the output pixel spacing in meters.                    | Any integer value. |
| `OutputPixSpacingDeg`    | Yes      | Specify a value for the output pixel spacing in decimal degrees.           | Any float value.   |
| `TargetAlignedPixel`     | No       | Align the coordinates of the extent of the output file to the values of the output pixel spacing,<br> such that the aligned extent includes the minimum extent. | `on`/`off` |
| `DemSource`              | Yes      | Selects the preferred DEM to process the image.                            | The following integers are valid:<br>`1` - CDEM<br>`2` - CDSM (CDEM+SRTM)<br>`3` - SRTM 30m (Canada)<br>`4` - SRTM 90m (World)<br>`6` - ASTER 30m (World)<br>`7` - SRTM 30m (World) | 
| `Projection`             | Yes      | Specifies the desired output projection.                                   | The following integers are valid:<br>`1` - UTM (auto) / NAD83  (CSRS)<br>`2` - UTM (auto) / WGS84<br>`4` - UTM / NAD83 (CSRS)<br>`5` - UTM / WGS84<br>`9` - Canada Atlas Lambert / NAD83 (EPSG:3978)<br>`11` - Canada Albers Equal Area / NAD83 (EPSG:102001)<br>`16` - Canada Crop Inventory Albers Equal Area / WGS84<br>`17` - NSIDC Sea Ice Polar Stereographic North / WGS84<br>`18` - NSIDC EASE-Grid 2.0 North / WGS84                 | TRUE    | 16            |
| `ProcessAllOutputLayers` | No       | When this option is selected, all output layers from previously applied methods will be ortho-rectified. | `on`/`off` |

**Output Layer Options:**

| Parameter     | Required | Description                                                                | Value      |
|---------------|----------|----------------------------------------------------------------------------|------------|
| `Product-302` | No       | Determines to include optional output layers as a digital elevation model. | `on`/`off` |

### Method 303 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999079" target="_blank">Mosaic</a>

| Parameter                | Required | Description                                                                        | Value                                                                                             |
|--------------------------|----------|------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| `OrthoMethod`            | Yes      | The rational function is currently the only available option.                      | The following integer is valid:<br>`1` - Rational Function                                        |
| `ImgResampling`          | Yes      | Specify the resampling method to be applied to the image.                          | The following integers are valid:<br>`1` - Nearest Neighbour<br>`2` - Bi-cubic<br>`3` - Bi-linear |
| `OutputPixSpacingMeters` | Yes      | Specify a value for the output pixel spacing in meters.                            | Any integer value. |
| `OutputPixSpacingDeg`    | Yes      | Specify a value for the output pixel spacing in decimal degrees.                   | Any float value.   |
| `TargetAlignedPixel`     | No       | Align the coordinates of the extent of the output file to the values of the output pixel spacing,<br> such that the aligned extent includes the minimum extent. | `on`/`off` |
| `DemSource`              | Yes      | Selects the preferred DEM to process the image.                                    | The following integers are valid:<br>`1` - CDEM<br>`2` - CDSM (CDEM+SRTM)<br>`3` - SRTM 30m (Canada)<br>`4` - SRTM 90m (World)<br>`6` - ASTER 30m (World)<br>`7` - SRTM 30m (World) | 
| `Projection`             | Yes      | Specifies the desired output projection.                                           | The following integers are valid:<br>`1` - UTM (auto) / NAD83  (CSRS)<br>`2` - UTM (auto) / WGS84<br>`4` - UTM / NAD83 (CSRS)<br>`5` - UTM / WGS84<br>`9` - Canada Atlas Lambert / NAD83 (EPSG:3978)<br>`11` - Canada Albers Equal Area / NAD83 (EPSG:102001)<br>`16` - Canada Crop Inventory Albers Equal Area / WGS84<br>`17` - NSIDC Sea Ice Polar Stereographic North / WGS84<br>`18` - NSIDC EASE-Grid 2.0 North / WGS84                 | TRUE    | 16            |

**Output Layer Options:**

| Parameter     | Required | Description                                                                        | Value      |
|---------------|----------|------------------------------------------------------------------------------------|------------|
| `Product-308` | No       | Determines whether to include optional output layers as a digital elevation model. | `on`/`off` |

## Category 500 - Radiometry

### Method 501 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999075" target="_blank">Convert to Sigma Nought</a>

No additional parameters for this method.

### Method 502 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999075" target="_blank">Convert to Beta Nought</a>

No additional parameters for this method.

### Method 503 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999075" target="_blank">Convert to Gamma Nought</a>

No additional parameters for this method.

## Category 600 - Polarimetry

### Method 601 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999096" target="_blank">Pauli Decomposition</a>

| Parameter     | Required | Description                                                                        | Value                                                          |
|---------------|----------|------------------------------------------------------------------------------------|----------------------------------------------------------------|
| `FilterSizeX` | Yes      | Enter the desired filter size in pixels (X).                                       | Integer values entered must be odd and may range from 1 to 17. |
| `FilterSizeY` | Yes      | Enter the desired filter size in lines (Y).                                        | Integer values entered must be odd and may range from 1 to 17. |

**Output Layer Options:**

| Parameter     | Required | Description                                                                        | Value      |
|---------------|----------|------------------------------------------------------------------------------------|------------|
| `Product-695` | No       | Pauli Alpha: (single, or odd) bounce scatterer components - Float                  | `on`/`off` |
| `Product-696` | No       | Pauli Beta: (double, or even) bounce scatterer components at 0 degree - Float      | `on`/`off` |
| `Product-697` | No       | Pauli Gamma: (double, or even) bounce scatterer components at 45 degrees - Float   | `on`/`off` |
| `Product-633` | No       | Pauli Alpha: (single, or odd) bounce scatterer components - Complex                | `on`/`off` |
| `Product-634` | No       | Pauli Beta: (double, or even) bounce scatterer components at 0 degree - Complex    | `on`/`off` |
| `Product-635` | No       | Pauli Gamma: (double, or even) bounce scatterer components at 45 degrees - Complex | `on`/`off` |

### Method 602 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999093" target="_blank">Freeman-Durden Decomposition</a>

| Parameter     | Required | Description                                              | Value                                                          |
|---------------|----------|----------------------------------------------------------|----------------------------------------------------------------|
| `FilterSizeX` | Yes      | Enter the desired filter size in pixels (X).             | Integer values entered must be odd and may range from 1 to 17. |
| `FilterSizeY` | Yes      | Enter the desired filter size in lines (Y).              | Integer values entered must be odd and may range from 1 to 17. |

**Output Layer Options:**

| Parameter     | Required | Description                                              | Value      |
|---------------|----------|----------------------------------------------------------|------------|
| `Product-625` | No       | Double (or even) bounce scatterer components.            | `on`/`off` |
| `Product-624` | No       | Volume scatterer components.                             | `on`/`off` |
| `Product-626` | No       | Surface (or single, or odd) bounce scatterer components. | `on`/`off` |

### Method 603 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999097" target="_blank">Touzi Decomposition</a>

| Parameter     | Required | Description                                                              | Value                                                             |
|---------------|----------|--------------------------------------------------------------------------|-------------------------------------------------------------------|
| `FilterSizeX` | Yes      | Enter the desired filter size in pixels (X).                             | Integer values entered must be odd and may range from 1 to 17.    |
| `FilterSizeY` | Yes      | Enter the desired filter size in lines (Y).                              | Integer values entered must be odd and may range from 1 to 17.    |
| `AngleUnit`   | Yes      | Selects the desired units (degrees or radians) for angle-type variables. | The following integers are valid:<br>`1` - Degree<br>`2` - Radian |

**Output Layer Options:**

| Parameter     | Required | Description                                                    | Value      |
|---------------|----------|----------------------------------------------------------------|------------|
| `Product-601` | No       | EV1 - Orientation Angle (psi)                                  | `on`/`off` |
| `Product-602` | No       | EV1 - Dominant Eigenvalue (lambda)                             | `on`/`off` |
| `Product-603` | No       | EV1 - Angle of the symmetric-scattering vector (Touzi alpha_s) | `on`/`off` |
| `Product-604` | No       | EV1 - Phase difference between vector components (Touzi phi)   | `on`/`off` |
| `Product-605` | No       | EV1 - Helicity (Touzi tau)                                     | `on`/`off` |
| `Product-606` | No       | EV2 - Orientation Angle (psi)                                  | `on`/`off` |
| `Product-607` | No       | EV2 - Dominant Eigenvalue (lambda)                             | `on`/`off` |
| `Product-608` | No       | EV2 - Angle of the symmetric-scattering vector (Touzi alpha_s) | `on`/`off` |
| `Product-609` | No       | EV2 - Phase difference between vector components (Touzi phi)   | `on`/`off` |
| `Product-610` | No       | EV2 - Helicity (Touzi tau)                                     | `on`/`off` |
| `Product-611` | No       | EV3 - Orientation Angle (psi)                                  | `on`/`off` |
| `Product-612` | No       | EV3 - Dominant Eigenvalue (lambda)                             | `on`/`off` |
| `Product-613` | No       | EV3 - Angle of the symmetric-scattering vector (Touzi alpha_s) | `on`/`off` |
| `Product-614` | No       | EV3 - Phase difference between vector components (Touzi phi)   | `on`/`off` |
| `Product-615` | No       | EV3 - Helicity (Touzi tau)                                     | `on`/`off` |

### Method 604 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999098" target="_blank">Polarimetric Discriminators</a>

| Parameter     | Required | Description                                        | Value                                                          |
|---------------|----------|----------------------------------------------------|----------------------------------------------------------------|
| `FilterSizeX` | Yes      | Enter the desired filter size in pixels (X).       | Integer values entered must be odd and may range from 1 to 17. |
| `FilterSizeY` | Yes      | Enter the desired filter size in lines (Y).        | Integer values entered must be odd and may range from 1 to 17. |

**Output Layer Options:**

| Parameter     | Required | Description                                        | Value      |
|---------------|----------|----------------------------------------------------|------------|
| `Product-653` | No       | Stokes Vector - S0 (Total power)                   | `on`/`off` |
| `Product-654` | No       | Stokes Vector - S1                                 | `on`/`off` |
| `Product-655` | No       | Stokes Vector - S2                                 | `on`/`off` |
| `Product-656` | No       | Stokes Vector - S3                                 | `on`/`off` |
| `Product-657` | No       | Degree of Polarization (m)                         | `on`/`off` |
| `Product-616` | No       | Sine of the latitude of the Stokes vector (s2chi)  | `on`/`off` |
| `Product-617` | No       | Sine of the longitude of the Stokes vector (s2psi) | `on`/`off` |
| `Product-618` | No       | Degree of linear polarization (ml)                 | `on`/`off` |
| `Product-619` | No       | Degree of circular polarization (mc)               | `on`/`off` |
| `Product-659` | No       | Linear polarization ratio (lpRatio)                | `on`/`off` |
| `Product-652` | No       | Circular polarization ratio (cpRatio)              | `on`/`off` |
| `Product-661` | No       | Coherency parameter (mu)                           | `on`/`off` |
| `Product-658` | No       | Relative H and V Phase Difference (delta)          | `on`/`off` |
| `Product-662` | No       | Alpha parameter in the compact H/alpha (alpha)     | `on`/`off` |
| `Product-663` | No       | Longitude of Stokes vector 2*psi (phi)             | `on`/`off` |

### Method 605 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999094" target="_blank">m-chi Decomposition</a>

| Parameter     | Required | Description                                                       | Value                                                          |
|---------------|----------|-------------------------------------------------------------------|----------------------------------------------------------------|
| `FilterSizeX` | Yes      | Enter the desired filter size in pixels (X).                      | Integer values entered must be odd and may range from 1 to 17. |
| `FilterSizeY` | Yes      | Enter the desired filter size in lines (Y).                       | Integer values entered must be odd and may range from 1 to 17. |

**Output Layer Options:**

| Parameter     | Required | Description                                                       | Value      |
|---------------|----------|-------------------------------------------------------------------|------------|
| `Product-627` | No       | Double (or even) bounce scatterer components (M-Chi 1)            | `on`/`off` |
| `Product-628` | No       | Volume scatterer components (M-Chi 2)                             | `on`/`off` |
| `Product-629` | No       | Surface (or single, or odd) bounce scatterer components (M-Chi 3) | `on`/`off` |

### Method 606 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999095" target="_blank">m-delta Decomposition</a>

| Parameter     | Required | Description                                                         | Value                                                          |
|---------------|----------|---------------------------------------------------------------------|----------------------------------------------------------------|
| `FilterSizeX` | Yes      | Enter the desired filter size in pixels (X).                        | Integer values entered must be odd and may range from 1 to 17. |
| `FilterSizeY` | Yes      | Enter the desired filter size in lines (Y).                         | Integer values entered must be odd and may range from 1 to 17. |

**Output Layer Options:**

| Parameter     | Required | Description                                                         | Value      |
|---------------|----------|---------------------------------------------------------------------|------------|
| `Product-630` | No       | Double (or even) bounce scatterer components (M-Delta 1)            | `on`/`off` |
| `Product-631` | No       | Volume scatterer components (M-Delta 2)                             | `on`/`off` |
| `Product-632` | No       | Surface (or single, or odd) bounce scatterer components (M-Delta 3) | `on`/`off` |

### Method 609 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999100" target="_blank">Compact Polarization to Circular Polarization to (RR, RL)</a>

**Output Layer Options:**

| Parameter     | Required | Description                                            | Value      |
|---------------|----------|--------------------------------------------------------|------------|
| `Product-687` | No       | RR Circular Polarization component (Intensity)         | `on`/`off` |
| `Product-688` | No       | RL Circular Polarization component (Intensity)         | `on`/`off` |
| `Product-641` | No       | RR Circular Polarization component (Complex Intensity) | `on`/`off` |
| `Product-642` | No       | RL Circular Polarization component (Complex Intensity) | `on`/`off` |

### Method 614 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999101" target="_blank">Quad-Pol. to Compact-Pol. (RH, RV)</a>

**Output Layer Options:**

| Parameter     | Required | Description                                           | Value      |
|---------------|----------|-------------------------------------------------------|------------|
| `Product-693` | No       | RH Compact Polarization component (Intensity)         | `on`/`off` |
| `Product-694` | No       | RV Compact Polarization component (Intensity)         | `on`/`off` |
| `Product-643` | No       | RH Compact Polarization component (Complex Intensity) | `on`/`off` |
| `Product-644` | No       | RV Compact Polarization component (Complex Intensity) | `on`/`off` |

### Method 615 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999101" target="_blank">Quad-Pol to Full Circular (RR, RL, LR, LL)</a>

**Output Layer Options:**

| Parameter     | Required | Description                                            | Value      |
|---------------|----------|--------------------------------------------------------|------------|
| `Product-689` | No       | RR Circular Polarization component (Intensity)         | `on`/`off` |
| `Product-690` | No       | RL Circular Polarization component (Intensity)         | `on`/`off` |
| `Product-691` | No       | LR Circular Polarization component (Intensity)         | `on`/`off` |
| `Product-692` | No       | LL Circular Polarization component (Intensity)         | `on`/`off` |
| `Product-645` | No       | RR Circular Polarization component (Complex Intensity) | `on`/`off` |
| `Product-646` | No       | RL Circular Polarization component (Complex Intensity) | `on`/`off` |
| `Product-647` | No       | LR Circular Polarization component (Complex Intensity) | `on`/`off` |
| `Product-648` | No       | LL Circular Polarization component (Complex Intensity) | `on`/`off` |

## Category 700 - Interferometry

### Method 701 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999105" target="_blank">Ground Deformation</a>

| Parameter               | Required                       | Description                                    | Value                                                                             |
|-------------------------|--------------------------------|------------------------------------------------|-----------------------------------------------------------------------------------|
| `SpatialAvg`            | Yes                            | Specifies a value for the spatial averaging.   | The following are valid integers:<br>`1` - x1<br>`2` - x2<br>`3` - x4<br>`4` - x8 |
| `prodEnh`               | Yes                            | Specifies a level for the product enhancement. | The following are valid integers:<br>`1` - Low<br>`2` - Medium<br>`3` - High      |
| `DemSource`             | Yes                            | Selects the preferred DEM for processing.      | The following integers are valid:<br>`1` - CDEM<br>`2` - CDSM (CDEM+SRTM)<br>`3` - SRTM 30m (Canada)<br>`4` - SRTM 90m (World)<br>`6` - ASTER 30m (World)<br>`7` - SRTM 30m (World) |
| `ProcessExtent`         | No                             | Specifies a sub-region for processing.         | `on`/`off`      |
| `ProcessExtentGeometry` | Yes if `ProcessExtent` is `on` | Process Specific Extent Geometry.              | A WKT geometry. |

**Output Layer Options:**

| Parameter     | Required | Description                               | Value      |
|---------------|----------|-------------------------------------------|------------|
| `Product-701` | No       | Digital elevation model                   | `on`/`off` |
| `Product-702` | No       | Coregistered intensity                    | `on`/`off` |
| `Product-703` | No       | Coherence                                 | `on`/`off` |
| `Product-704` | No       | Coherence (filtered)                      | `on`/`off` |
| `Product-705` | No       | Wrapped phase                             | `on`/`off` |
| `Product-706` | No       | Wrapped phase (filtered)                  | `on`/`off` |
| `Product-715` | No       | Unwrapped phase                           | `on`/`off` |
| `Product-707` | No       | Range displacements                       | `on`/`off` |
| `Product-708` | No       | Range displacements time series and rates | `on`/`off` |

### Method 702 - <a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/Help/user_docs/sar_toolbox_definitions/EODMS_ST_Method_Definition_v3.4_utf8.htm#_Toc69999106" target="_blank">Very Large Ground Deformation</a>

| Parameter               | Required                       | Description                                                    | Value                                                                             |
|-------------------------|--------------------------------|----------------------------------------------------------------|-----------------------------------------------------------------------------------|
| `SpatialAvg`            | Yes                            | Specifies a value for the spatial averaging.                   | The following are valid integers:<br>`1` - x1<br>`2` - x2<br>`3` - x4<br>`4` - x8 |
| `prodEnh`               | Yes                            | Specifies a level for the product enhancement.                 | The following are valid integers:<br>`1` - Low<br>`2` - Medium<br>`3` - High      |
| `DemSource`             | Yes                            | Selects the preferred DEM for processing.                      | The following integers are valid:<br>`1` - CDEM<br>`2` - CDSM (CDEM+SRTM)<br>`3` - SRTM 30m (Canada)<br>`4` - SRTM 90m (World)<br>`6` - ASTER 30m (World)<br>`7` - SRTM 30m (World) |
| `ProcessExtent`         | No                             | Specifies a sub-region for processing.                         | `on`/`off`      |
| `ProcessExtentGeometry` | Yes if `ProcessExtent` is `on` | Process Specific Extent Geometry.                              | A WKT geometry. |

**Output Layer Options:**

| Parameter     | Required | Description                                                    | Value      |
|---------------|----------|----------------------------------------------------------------|------------|
| `Product-709` | No       | Digital elevation model                                        | `on`/`off` |
| `Product-710` | No       | Coregistered intensity                                         | `on`/`off` |
| `Product-711` | No       | Azimuth/range displacements                                    | `on`/`off` |
| `Product-712` | No       | Azimuth/range displacements time series and rates              | `on`/`off` |
| `Product-713` | No       | 3D displacements (surface parallel flow)                       | `on`/`off` |
| `Product-714` | No       | 3D displacements time series and rates (surface parallel flow) | `on`/`off` |