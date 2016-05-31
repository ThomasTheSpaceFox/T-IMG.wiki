# LIBTIMG.py
The T-IMG python library     
      
## functions:
         
 - TIMGfiledraw:   
Draw the specified TIMG image file.                
`LIBTIMG.TIMGfiledraw(filetodraw)`        
        
 - gettitle:      
return the title of the specified TIMG image file.    v        
`LIBTIMG.gettitle(file-to-get-title-from)`
       
 - getcharmode:     
return the character mode of the specified TIMG image file.             
`LIBTIMG.getcharmode(file-to-get-charmode-from)`
        
 - inline:     
interpret TIMG graphics, in-line, straight from your python program!         
no .TIMG files needed. it does honor real newlines as well as newlines specified by a "-"       
note that this function returns the interpeted form of the data. it does *NOT* print it.           
`LIBTIMG.inline("AACI-53SA")`       
        
 - charcodedump:       
returns the raw TIMG character codes from the specified TIMG image.        
`LIBTIMG.charcodedump(file-to-get-charcodes-from)`
        
       
 - TIMGprep:    
returns a properly formatted TIMG image file structure. ready to be saved into a .TIMG file.       
`LIBTIMG.TIMGprep(charcodedata, charmode, pictitle)`      

 - TIMGmode2expand:       
returns mode 1 equivalents of directly provided mode 2 TIMG data, (needed to avoid squash distortion for displaying mode 2 data with inline function)       
`LIBTIMG.TIMGmode2expand(charcodedata)`
       