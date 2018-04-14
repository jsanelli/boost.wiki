Choose [Boost](https://www.boost.org/)  

Spin up a virtual machine (guestname = boost, appliance = stretch.ova)  
* $ ./import boost stretch  
* $ ./startAndGetIpAddress boost  
* $ ./sshGuest  

Install git  
* $ sudo apt-get update  
* $ sudo apt-get install git -y  
* $ git --version (git version 2.11.0)  

Ensure sufficient disk space  
* $ df -h|grep sda  
* Filesystem      Size  Used Avail Use% Mounted on  
* /dev/sda1       2.8G  2.7G     0 100% /  

[Get Started](https://github.com/boostorg/boost/wiki/Getting-Started)  
* git is already installed
* clone the Super-project for modularized Boost $ git clone --recursive https://github.com/boostorg/boost.git (use https instead of ssh because access rights)  