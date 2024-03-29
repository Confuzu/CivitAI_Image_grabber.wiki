# Welcome to the CivitAI_Image_grabber wiki!

### ## This Page is for the more Tech Stuff i changed in the Script. 

## Patch Notes 

Changed the Data that will be written in the JSON File with Option 3 TAG search. <br /> 

For each image that can be found under several tags, only the most recent data is written to the JSON file, along with every tag under which the image has already been downloaded. 

 "path": image_path, <br /> 
            "quality": quality, <br /> 
            "download_date": current_date, <br /> 
            "tags": merged_tags, <br /> 
            "url": url <br /> 


