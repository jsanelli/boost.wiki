Choose [Boost](https://www.boost.org/)  

Spin up a virtual machine (guestname = boost, appliance = stretch.ova)  
* ./import boost stretch  
* ./startAndGetIpAddress boost  
* ./sshGuest  

Install git  
* sudo apt-get update  
* sudo apt-get install git -y  
* git --version (git version 2.11.0)  