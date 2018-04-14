Choose [Boost](https://www.boost.org/)  

Spin up a virtual machine (VM) (guestname = boost, appliance = boost.ova) (minimal Debian stretch 9.4)  
* $ ./import boost boost  
* $ ./startAndGetIpAddress boost  
* $ ./sshGuest  

Install sudo
* # apt-get install sudo  
* # usermod -aG sudo username  
* logout username  

Install git  
* $ sudo apt-get update  
* $ sudo apt-get install git -y  
* $ git --version (git version 2.11.0)  

[Get Started](https://github.com/boostorg/boost/wiki/Getting-Started) 
* clone the Super-project for modularized Boost $ git clone --recursive https://github.com/boostorg/boost.git (use https instead of ssh because access rights)   

