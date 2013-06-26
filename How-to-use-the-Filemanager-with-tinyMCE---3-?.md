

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