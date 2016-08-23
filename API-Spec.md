#Filemanager-2.0 API Spec

FM2 will base it's api on the JSON API 1.0 spec located at [JSON API](http://jsonapi.org/)  Currently, the api closely resembles the original connector, so moving to this spec is a work in progress.

The ui will have an api endpoint defined in the fm2.ui.config.json file under config.options.apiEndpoint, it is currently named config.options.fileConnector.  This endpoint will point to an api with the following format.

##Endpoints
###"/"
GET ?path=/path  
* Get the listing for the specified path  

POST {"path": "/folder/file.ext"}  
* Save a new file  

PUT {"path": "/folder/file.ext"}  
* replace the file  

DELETE ?path=/path/file.txt || path=/folder  
* Delete the item  

###"/item"
GET ?path=/path/file.txt || path=/folder  
* Get the details for the item  

PUT ?path=/path/file.txt || path=/folder &newPath=/newFolder  
* Move the item to the new path  

###"/download"
GET ?path=/path/file.txt || path=/folder  
* Download the item at the path, either a file, or a zipped directory  

###"/folder"
POST {"path": "/folder/file.ext", name: "new folder name"}  
* Create a new folder at the provided path  

## Reponses
Responses will be formatted in the following format.

```JSON
{
    data: [],
    errors: []
}
```

The errors array should only exist when errors exist, making error checking as easy as if(obj.errors).  Data should come back as an array of item objects whether it's 1 or a million objects.  The item format looks like this

```JSON
{
	"path":"/invoiceLayoutJSON.txt",
	"directPath":"/static/invoiceLayoutJSON.txt",
	"filename":"invoiceLayoutJSON.txt",
	"fileType":"txt",
	"isDirectory":false,
	"properties":{
		"dateCreated":"2016-08-15T16:18:28.890Z",
		"dateModified":"2016-08-15T16:18:28.891Z",
		"filemtime":"2016-08-15T16:18:28.891Z",
		"height":0,
                "width":0,
                "size":1963
		},
	"title":"invoiceLayoutJSON.txt",
	"key":"/invoiceLayoutJSON.txt"
}
```