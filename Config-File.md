## Config File

The **config.ini** file is located in the same folder as the eodms_orderdownload.py script.

### Config Entries

#### [Script] downloads

The folder location where the images will be downloaded. The path can be a relative path or absolute. If the path is relative, the folder(s) will be put into the script folder.

Leave this parameter blank if you want to use the default which is the "downloads" folder under the script folder.

#### [Script] results

The folder location where the CSV files containing the download results will be placed. The path can be a relative path or absolute. If the path is relative, the folder(s) will be put into the script folder.

Leave this parameter blank if you want to use the default which is the "results" folder under the script folder.

#### [Script] log

The folder location where the log file will be saved. The path can be a relative path or absolute. If the path is relative, the folder(s) will be put into the script folder.

Leave this parameter blank if you want to use the default which is the "log" folder under the script folder.

#### [Script] timeout_query

The total timeout time, in seconds, for queries to the RAPI.

#### [Script] timeout_order

The total timeout time, in seconds, for orders sent to the RAPI.

There is a separate timeout option for orders since the time to get orders can take quite a while depending on the number of orders for the user.

#### [Script] keep_results

The most recent time to keep the files in the results folder. Must be a time interval such as '1 month', '5 days' or '1 year'. Default is 1 month.

#### [Script] keep_downloads

The most recent time to keep the files in the downloads folder. Must be a time interval such as '1 month', '5 days' or '1 year'. Default is 1 month.

#### [RAPI] username

The username of the EODMS account used to search, order and download. Once entered, this username will always be used if no username is [specified in the command-line](Script-Parameters#username--password).

If left blank, the script will prompt you for a username if no username is [specified in the command-line](Script-Parameters#username--password). The script will then ask if you want to store the username for later sessions; the username will be saved here.

#### [RAPI] password

The password of the EODMS account used to search, order and download. Once entered, this password will always be used if no password is [specified in the command-line](Script-Parameters#username--password).

The password is encrypted using Python so you can only enter the password using the script. **DO NOT enter your password manually into this file**.

#### [RAPI] access_attempts

The number of times the script will attempt to send a query to the RAPI before the script exits.

#### [RAPI] max_results

The maximum number of results to search in the RAPI.