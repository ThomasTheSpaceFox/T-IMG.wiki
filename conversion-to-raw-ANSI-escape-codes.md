**T-CODE-RAW.sh** is a conversion script that will output raw escape codes to a file called `output-raw.txt`       
       
**TIMGTRANS-RAW.sh** is a batch conversion script that will automatically pass all .TIMG files **_in the directory TIMGTRANS-RAW.sh is in_** through the above converter script, and name each new TCR file accordingly. for example: `sample.TIMG` will be converted, and the resulting TCR file will be called `sample.TCR`       
        
Please ensure T-CODE-RAW.sh is in the same directory as TIMGTRANS-RAW.sh       
      
the resulting TCR files can be opened and printed in python as text data for example. and can also be used in bash with the `cat` command. and in both cases should display properly. Also the TCR files should display much faster than TIMG images being drawn by T-IMG.sh    

for information specific to the python version of T-CODE-RAW see [[Python|Python#t-code-rawpy]]