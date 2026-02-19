> **NOTE**: Even though the eodms-cli has the option to submit SAR Toolbox requests, not all users have permission and will receive a validation error when submitting. Please contact the EODMS Team at eodms-sgdot@nrcan-rncan.gc.ca for more information.

The eodms-cli provides prompt entry when submitting SAR Toolbox requests. The script converts the entries into a JSON request which is sent to the SAR Toolbox for ordering.

However, you can also create your own JSON request and submit it using the `-st` flag of the eodms-cli. This section provides information on the JSON request.

```json
{
    "items": [
        {
            "collectionId": "RCMImageProducts",
            "recordId": "8538795",
            "parameters": {}
        },
        {
            "collectionId": "RCMImageProducts",
            "recordId": "8526252",
            "parameters": {}
        },
        {
            "collectionId": "RCMImageProducts",
            "recordId": "8502911",
            "parameters": {}
        }
    ],
    "destinations": [],
    "vapRequest": {
        "sequence": {
            "sequence_1": "My Convert to Gamma Nought",
            "sequence_2": "My Incidence Angle Extraction",
            "sequence_3": "My Lee (G)",
            "sequence_4": "My Mosaic"
        },
        "method": {
            "method-503-1": {
                "Category": "500",
                "Method": "503",
                "LabelName": "My Convert to Gamma Nought",
                "DeliverOutputFile": "on",
                "SaveOutputFormat": "1"
            },
            "method-104-1": {
                "Category": "100",
                "Method": "104",
                "LabelName": "My Incidence Angle Extraction",
                "DeliverOutputFile": "on",
                "SaveOutputFormat": "1",
                "Product-102": "on",
                "Product-103": "on"
            },
            "method-209-1": {
                "Category": "200",
                "Method": "209",
                "LabelName": "My Lee (G)",
                "FilterSizeX": "5",
                "FilterSizeY": "5",
                "DeliverOutputFile": "on",
                "SaveOutputFormat": "1"
            },
            "method-303-1": {
                "Category": "300",
                "Method": "303",
                "LabelName": "My Mosaic",
                "OrthoMethod": "1",
                "ImgResampling": "1",
                "OutputPixSpacingMeters": "5",
                "OutputPixSpacingDeg": "0.000064",
                "DemSource": "1",
                "Projection": "1",
                "OverlapMode": "3",
                "DeliverOutputFile": "on",
                "SaveOutputFormat": "1",
                "Product-308": "on"
            }
        },
        "deliveryLocation": "DOWNLOAD",
        "HHPol": "on",
        "HVPol": "on",
        "pr_users_username": "my_username"
    }
}
```

## Image Items

In the above example, 3 RCM products are set under the `items` list. Each item should include:

```json
"collectionId": "RCMImageProducts",
"recordId": "8538795",
"parameters": {}
```

| Parameter      | Description                                                |
|----------------|------------------------------------------------------------|
| `collectionId` | The Collection Id of the image product.                    |
| `recordId`     | The Record Id (Sequence Id) of the image product.          |
| `parameters`   | The parameters for the order (can be an empty dictionary). |

## Destinations

If you want to use the eodms-cli default download location, leave this parameter as a blank list.

## vapRequest

The `vapRequest` determines what is sent to the SAR Toolbox.

### Polarizations

Each polarization must be a separate entry with a value of `"on"`. No entry is necessary if the polarization is not used.

```json
"HHPol": "on"
```

| Parameter | Description                                               |
|-----------|-----------------------------------------------------------|
| `AllPol`  | Uses all polarizations common between each image product. |
| `CHPol`   | Uses the CH polarization for all sequences.               |
| `CVPol`   | Uses the CV polarization for all sequences.               |
| `HHPol`   | Uses the HH polarization for all sequences.               |
| `HVPol`   | Uses the HV polarization for all sequences.               |
| `VVPol`   | Uses the VV polarization for all sequences.               |
| `VHPol`   | Uses the VH polarization for all sequences.               |

### pr_users_username

This should be set to your EODMS username.

```json
"pr_users_username": "my_username"
```

### Delivery Location

For the eodms-cli, this should be set to `"DOWNLOAD"`.

```json
"deliveryLocation": "DOWNLOAD"
```

### Methods

Each method needs to be separate entry under the `method` parameter with a key:

`method-<method-id>-<method-counter>`

where:

- `method-id`: Each Method has a unique Id
- `method-counter`: Starting at 1, a counter for each additional duplicate method entry

#### Required Method Parameters

Each method must have the following parameters:

| Parameter   | Description                                                             |
|-------------|-------------------------------------------------------------------------|
| `Category`  | The parent Category Id for the method.                                  |
| `Method`    | The Method Id.                                                          |
| `LabelName` | The label name for the Method (can be any value but need to be unique). |

#### Other Method Parameters

The other method parameters (required or optional) are unique to each Method. For a list of specific Method parameters, see [Method Parameters](./Method-Parameters).

### Sequences

Finally, the last entry to add to the `vapRequest` is the `sequence` dictionary. This determines what order the various methods should be run in the SAR Toolbox.

The sequence is important as some methods cannot be run before or after other methods (see [Process 5 - Method Sequence](./Process-5#method-sequence))

Each `sequence` key should be `sequence_<sequence-counter>` while each `sequence` value should be the `LabelName` entries from the `methods`.

In this example, the "My Convert to Gamma Nought" is first since that method cannot be run after any other.

```json
"sequence": {
    "sequence_1": "My Convert to Gamma Nought",
    "sequence_2": "My Incidence Angle Extraction",
    "sequence_3": "My Lee (G)",
    "sequence_4": "My Mosaic"
}
```