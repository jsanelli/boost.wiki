### Choose [Boost](https://www.boost.org/)  

### Prepare Host  
Spin up a virtual machine (VM) (guestname = boost, appliance = boost.ova) (minimal Debian stretch 9.4)  
* $ ./import boost boost  
* $ ./startAndGetIpAddress boost  
* $ ./sshGuest  

### [Install International Components for Unicode (ICU)](http://www.linuxfromscratch.org/blfs/view/svn/general/icu.html)

### [Getting Started on Unix Variants](https://www.boost.org/doc/libs/1_67_0/more/getting_started/unix-variants.html)  
* su -l  
[Download version 1.67.0](https://www.boost.org/users/history/version_1_67_0.html)  
* wget https://dl.bintray.com/boostorg/release/1.67.0/source/boost_1_67_0.tar.bz2  

Install to /usr/local/boost_1_67_0  
* tar --bzip2 -xf boost_1_67_0.tar.bz2 -C /usr/local/ 
* rm boost_1_67_0.tar.bz2  
* cd /usr/local/boost_1_67_0  
* [Bootstrap Boost.Build](https://github.com/jsanelli/boost/wiki/Bootstrap-Boost.Build)  
* [Build Boost](https://github.com/jsanelli/boost/wiki/Build-Boost)  

[bjam Installation](https://theboostcpplibraries.com/introduction-installation)  
* Run bjam ./bjam install --/usr/local  
* exit  