
## The filemanager does not work anymore after last update?

Please compare [filemanager.config.js.default](https://github.com/simogeo/Filemanager/blob/master/scripts/filemanager.config.js.default) to your JS config file to be sure a new config vars has not be added or renamed.


## I get an error uploading some files

This is probably a file size upload limit issue. [fileSizeLimit](https://github.com/simogeo/Filemanager/blob/master/scripts/filemanager.config.js.default#L68) config option allow you to set the file limit for transfer. But server settings (`upload_max_filesize` and `post_max_size` in php.ini) may overwrite this value if filesize is inferior. This should display an error message when uploading if [upload.multiple](https://github.com/simogeo/Filemanager/blob/master/scripts/filemanager.config.js.default#L64) is set to `false` but may cause a javascript issue when [upload.multiple](https://github.com/simogeo/Filemanager/blob/master/scripts/filemanager.config.js.default#L64) is set to `true` since it relies on [dropzone.js].(http://dropzonejs.com/)
