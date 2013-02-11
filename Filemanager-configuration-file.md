The Filemanager uses now a JSON file for sharing configuration between the client-side (javascript part) 
 and the server-side (connector part).

The default configuration file is listed below : 


## This _options_ section
culture : Set culture to display localized messages. Available languages are listed in [languages folder](https://github.com/simogeo/Filemanager/tree/master/scripts/languages).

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