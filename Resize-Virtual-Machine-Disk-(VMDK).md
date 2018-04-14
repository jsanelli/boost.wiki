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
* :~/VirtualBox VMs/boost$ vboxmanage clonehd "boost-disk001.vmdk" "temp.dvi" --format vdi  
* vboxmanage modifyhd "temp.dvi" --resize --6000  
* manually archive existing vmdk  
* manually reslease and remove existing vmdk  
* vboxmanage clonehd "temp.dvi" "boost-disk001.vmdk" --format vmdk  
* manually add new vmdk to VM  
* manually resize partition  
* Filesystem      Size  Used Avail Use% Mounted on  
*  /dev/sda1       4.8G  1.3G  3.3G  28% /  