The Filemanager uses now a JSON file for sharing configuration between the client-side (javascript part) 
 and the server-side (connector part).

The default configuration file is visible below : 


## The _options_ section

`culture` Default value _"en"_. Set culture to display localized messages. Available languages are listed in [languages folder](https://github.com/simogeo/Filemanager/tree/master/scripts/languages).

`lang` Default value _"php"_. Set this to the server side language you wish to use - options: php, jsp, lasso, asp, cfm, ashx, asp, pl.

`defaultViewMode` Default value _"grid"_. Set default view mode : 'grid' or 'list'

`autoload` Default value _true_. Autoload text in GUI - If set to false, set values manually into the HTML file

`showFullPath` Default value _false_. Display full path or not.

`browseOnly` Default value _false_. Allow users to browse only. Prevent upload/dowload and others interactions.

`showConfirmation` Default value _true_. Do show a confirmation message after running actions

`showThumbs` Default value _true_. Show image previews in grid/list views?

`dateFormat` Default value _"d M Y H:i"_. Format of the date to display, related to connector. For example see date function page for PHP : http://www.php.net/manual/en/function.date.php 

`fileRoot`. Default value _false_. The application will determine the path itself. Can be overwritten, to display a folder not located under Server root directory.

`relPath`. Default value _false_. The application will determine the path itself. Can be overwritten, to display a folder not located under Server root directory.

`plugins`. Plugins to init. Implementation not completed yet.

## _security_ section

`uploadPolicy`. Default value _"DISALLOW_ALL"_. takes value "ALLOW_ALL" / "DISALLOW_ALL". If is set to "DISALLOW_ALL", only files with extensions contained in _uploadRestrictions_ array will be allowed. If is set to "ALLOW_ALL", all files will be accepted for upload except for files with extensions contained in _uploadRestrictions_.

`uploadRestrictions`. Fix restrictions on upload checking extension files. 


## _upload_ section

`overwrite` Default value _false_. If set to _true_, files will be overwritten on uploads if they have same names. If set to _false_, an index will be added.

`imagesOnly` Default value _false_. If set to _true_, only images are accepted for upload.

`fileSizeLimit` Default value _16_.  File size limit for HTML5 file size check. In MB.


## _exclude_ section

`unallowed_files` Array of files excluded from listing.

`unallowed_folders` Array of folders excluded from listing.

`unallowed_files` Files excluded from listing, using REGEX.

`unallowed_folders` Folders excluded from listing, using REGEX.

```javascript
{
    "options": {
        "culture": "en",
        "lang": "php",
        "defaultViewMode": "grid",
        "autoload": true,
        "showFullPath": false,
        "browseOnly": false,
        "showConfirmation": true,
        "showThumbs": true,
        "dateFormat": "d M Y H:i",
        "fileRoot": false,
        "relPath": false,
        "plugins": []
    },
    "security": {
        "uploadPolicy": "DISALLOW_ALL",
        "uploadRestrictions": [
            "jpg",
            "jpeg",
            "gif",
            "png",
            "txt",
            "pdf",
            "odp",
            "ods",
            "odt",
            "rtf",
            "doc",
            "docx",
            "xls",
            "xlsx",
            "ppt",
            "pptx",
            "ogv",
            "mp4",
            "webm",
            "ogg",
            "mp3",
            "wav"
        ]
    },
    "upload": {
    	"overwrite": false,
    	"imagesOnly": false,
    	"fileSizeLimit": 30
    },
    "exclude": {
    	"unallowed_files": [".htaccess"],
    	"unallowed_dirs": ["_thumbs",".CDN_ACCESS_LOGS", "cloudservers"],
    	"unallowed_files_REGEXP": "/^\\./uis",
    	"unallowed_dirs_REGEXP": "/^\\./uis"
    },
    "images": {
        "imagesExt": ["jpg",            "jpeg",  "gif", "png"]
    },
    "videos": {
        "showVideoPlayer": true,
        "videosExt": [
            "ogv",
            "mp4",
            "webm"
        ],
        "videosPlayerWidth": 400,
        "videosPlayerHeight": 222
    },
    "audios": {
        "showAudioPlayer": true,
        "audiosExt": [
            "ogg",
            "mp3",
            "wav"
        ]
    },
    "extras": {
        "extra_js": [],
        "extra_js_async": true
    },
    "icons": {
    	"path": "images/fileicons/",
    	"directory": "_Open.png",
    	"default": "default.png"
    }
}
```