![Runtime Files Downloader Documentation](https://github.com/gtreshchev/RuntimeFilesDownloader/raw/main/Resources/Documentation/banner.jpg)

Runtime Files Downloader is an open-source plugin for downloading files over HTTP / HTTPS at runtime.

## How to install
There're two ways to install the plugin:
1. [Through the marketplace](https://www.unrealengine.com/marketplace/product/runtime-files-downloader).
2. Manual installation. Select and download [the release](https://github.com/gtreshchev/RuntimeFilesDownloader/releases) for the required engine version, extract the archive into your plugins project folder to get the following path: **"[ProjectName] / Plugins / RuntimeFilesDownloader"**.

## How to use
If you need to save a file to storage, then you need to call **Download File To Storage** function.

![Download File To Storage node](https://github.com/gtreshchev/RuntimeFilesDownloader/raw/main/Resources/Documentation/downloadfiletostorage.jpg)

If you do not need to save the file, but just get access to the downloaded content, then you need to call **Download File To Memory** function.

![Download File To Memory node](https://github.com/gtreshchev/RuntimeFilesDownloader/raw/main/Resources/Documentation/downloadfiletomemory.jpg)

Optional: Enter a MIME type in Content Type to specify the type of file to download.

[A list of the most common MIME types is listed here.](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types)

Please note that when downloading a file into memory, the maximum size is about 2 GB (this is the maximum size of the TArray<uint8> container type)

## Example for downloading a file to storage
![](https://github.com/gtreshchev/RuntimeFilesDownloader/raw/main/Resources/Documentation/fullexample.jpg)