A [dedicated page](http://www.tinymce.com/wiki.php/TinyMCE3x:How-to_implement_a_custom_file_browser) explains how to integrate an external Filemanager to TinyMCE v3.

Few changes are required for TinyMCE 4, please see the code below :

    file_browser_callback : function(field_name, url, type, win) { 
		
		    var cmsURL = 'index.html?&field_name='+field_name+'&lang='+tinymce.settings.language;
		    
		    if(type == 'image') {		    
		    	cmsURL = cmsURL + "&type=images";
		    }
		
		    tinyMCE.activeEditor.windowManager.open({
		        file : cmsURL,
		        title : 'Filemanager',
		        width : window.innerWidth * 0.8,
		        height : window.innerHeight * 0.8,
		        resizable : "yes",
		        close_previous : "no"
		    });		    

		}

Note that `field_name` parameter passed into the url is mandatory to return back the value. 