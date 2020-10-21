## How to use scripts

* **getHspStatCacLink.py**  
    Generates CSV file with reason of backhauling rejects for all terminals
    Usage: `python getHspStatCacLink.py [-s] [<filename>]  `  
_Options:_  
&nbsp;&nbsp;**-s** : special option, if enabled script will clear statistic after execution (handful in case of running with cron to collect data over time)  
&nbsp;&nbsp;**filename** : file_name to save data, if not specified default will be used: stat_cac_link.csv

* **getHspTeleCacGlobal.py**  
    Generates CSV file with reason of backhauling rejects for all terminals
    Usage: `python getHspTeleCacGlobal.py [<filename>]  `  
_Options:_  
&nbsp;&nbsp;**filename** : file_name to save data, if not specified default will be used: stat_cac_link.csv  
Should be added to cron to generate data over time

* **getBufVsatsOwners.py**  
    Generates CSV file buffer usage per VSAT, should be run with cronjob to generate data over time  
    Usage: `python getBufVsatsOwners.py [<filename>]  `    
_Options:_    
&nbsp;&nbsp;**filename** : file_name to save data, if not specified default will be used: test.csv    
Should be added to cron to generate data over time    

**Example of cron that will an script every minute:**   
&nbsp;&nbsp;`*/1 * * * * /usr/bin/python /root/getHspTeleCacGlobal.py statSDRdata.scv`    

