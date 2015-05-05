There is 2 ways to restrict upload regarding file extension with a logic similar to [Apache access control](http://httpd.apache.org/docs/2.2/howto/access.html).

By default, [allowed extensions](https://github.com/simogeo/Filemanager/blob/master/scripts/filemanager.config.js.default#L32) are listed as an array into `uploadRestrictions` variable.

In _scripts/filemanager.config.js_  find the [Security policy section](https://github.com/simogeo/Filemanager/wiki/Filemanager-configuration-file#the-security-section) and edit config variables :

```javascript
    //Security policy : take value "ALLOW_ALL" / "DISALLOW_ALL"
    var uploadPolicy = "DISALLOW_ALL";
    var uploadRestrictions = ['jpg', 'jpeg', 'gif', 'png', 'txt', 'pdf', 'odp', 'ods', 'odt', 'rtf', 'doc', 'docx', 'xls', 'xlsx', 'ppt', 'pptx', 'ogv', 'mp4', 'webm', 'ogg', 'mp3', 'wav'];

```

1. Setting _uploadPolicy_ with **DISALLOW_ALL** value means, by default the filemanager won't accept any uploads except for files having extensions mentioned into _uploadRestrictions_ array.
2. Setting _uploadPolicy_ with **ALLOW_ALL** value means, by default the filemanager will accept any type of files for upload except for files having extensions mentioned into _uploadRestrictions_ array.