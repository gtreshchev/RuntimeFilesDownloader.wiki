![Runtime Files Downloader Documentation](https://github.com/gtreshchev/RuntimeFilesDownloader/raw/main/Resources/Documentation/banner.jpg)

Runtime Files Downloader is an open-source plugin for downloading files over HTTP / HTTPS at runtime.

**Note that the maximum supported download size is approximately 2 GB.**

## How to install
There are two ways to install the plugin:
1. [Through the marketplace](https://www.unrealengine.com/marketplace/product/runtime-files-downloader).
2. Manual installation. Select and download [the release](https://github.com/gtreshchev/RuntimeFilesDownloader/releases) for the required engine version, extract the archive into your plugins project folder to get the following path: **"[ProjectName] / Plugins / RuntimeFilesDownloader"**.

## How to use
If you need to save a file to storage, then you need to call **DownloadFileToStorage** function.

![Download File To Storage node](https://github.com/gtreshchev/RuntimeFilesDownloader/raw/main/Resources/Documentation/downloadfiletostorage.jpg)

If you do not need to save the file, but just get access to the downloaded content, then you need to call **DownloadFileToMemory** function.

![Download File To Memory node](https://github.com/gtreshchev/RuntimeFilesDownloader/raw/main/Resources/Documentation/downloadfiletomemory.jpg)

Optionally, you can specify the type of file to download by entering a MIME type in the `Content Type` field.

[A list of the most common MIME types is listed here.](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types)

After the download has started, you can cancel it using the **CancelDownload** function.

![Cancel Download node](https://github.com/gtreshchev/RuntimeFilesDownloader/raw/main/Resources/Documentation/canceldownload.jpg)

## Example for downloading a file to storage
![](https://github.com/gtreshchev/RuntimeFilesDownloader/raw/main/Resources/Documentation/fullexample.jpg)

## Live example
[There is an example of a simple Android game that demonstrates the plugin's ability.](https://play.google.com/store/apps/details?id=hop.dash)