Ensure sufficient disk space  
* $ df -h|grep sda  
* Filesystem      Size  Used Avail Use% Mounted on  
* /dev/sda1       2.8G  2.7G     0 100% /  

Respin VM with larger sda1  
* ./acpi boost  
* ./unregister boost  
* $ df -h|grep sda  
* Filesystem      Size  Used Avail Use% Mounted on  
* /dev/sda1       2.8G  1.3G  1.5G  46% /  
* 1.5G available  (need ~ 1.5G, so resize from 2.8G to x.xG)  

[Derek Molloy](http://derekmolloy.ie/resize-a-virtualbox-disk/)  
[Tal Gimani](https://www.youtube.com/watch?v=Ujd72kRMfFM)  