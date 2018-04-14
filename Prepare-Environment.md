Choose [Boost](https://www.boost.org/)  

Spin up a virtual machine (VM) (guestname = boost, appliance = stretch.ova)  
* $ ./import boost stretch  
* $ ./startAndGetIpAddress boost  
* $ ./sshGuest  

Install git  
* $ sudo apt-get update  
* $ sudo apt-get install git -y  
* $ git --version (git version 2.11.0)  

[Get Started](https://github.com/boostorg/boost/wiki/Getting-Started)  
* git is already installed
* clone the Super-project for modularized Boost $ git clone --recursive https://github.com/boostorg/boost.git (use https instead of ssh because access rights)   
* fatal: cannot create directory at 'include': No space left on device  
* Spin a VM with more disk space  
* Resize existing appliance [Resize Virtual Machine Disk (VMDK)](https://github.com/jsanelli/boost/wiki/Resize-Virtual-Machine-Disk-(VMDK))
* retry clone

