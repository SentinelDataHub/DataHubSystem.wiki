
## First time installation
### Add dhus users and group
Being root create the dhus user account and user private group   
`useradd -r -s /bin/bash dhus` 

The -r switch allow adding it as system user, not obliged to comply with normal policies (such as password expiry period, for example).
### Installation of package
Being dhus, create the installation directory [DHuS_directory] 

`mkdir [DHuS_directory]`   
Create the mandatory directories: 

    mkdir -p [DHuS_directory]/data-local 
    mkdir -p [DHuS_directory]/var/
    mkdir -p [DHuS_directory]/var/incoming 
    mkdir –p [DHuS_directory]/logs 

In case root is used, ensure that the following directories are all owned by dhus user:

`chown -R dhus:dhus [DHuS_directory]  [DHuS_directory]/data-local [DHuS_directory]/var [DHuS_directory]/var/incoming`

Being dhus user,   
`su – dhus`

Run installation script from [DHuS_directory] directory:  
`cd [DHuS_directory]`

`./dhus-software-0.4.3-5-2-distribution.shar`

Confirm [DHuS_directory]  installation directory and let the script install the package.  
***

After few minutes the following directories and files will be created:

    [DHuS_directory]/etc
    [DHuS_directory]/lib
    [DHuS_directory]/start.sh
    [DHuS_directory]/stop.sh
    [DHuS_directory]/restart.sh
    [DHuS_directory]/etc/dhus.xml
    [DHuS_directory]/etc/log4j2.xml.

***
Modify 
[DHuS_directory]/start.sh, [DHuS_directory]/etc/log4j2.xml,[DHuS_directory]/etc/dhus.xml according the configuration needs.