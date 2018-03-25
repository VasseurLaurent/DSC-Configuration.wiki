# Welcome to the BasicConfiguration script 

## Feature presentation

This script provides you to configure Windows server basic configuration : 
* Allow SNMP protocol
* Allow RDP connection only with secure authentication
* Setup server name
* Configure network interface

## Prerequisite 

This script uses module which aren't not Powershell native. To install them, open a Powershell terminal (with administration permission) and install them : 

```Powershell

Install-Module xRemoteDesktopAdmin
Install-Module xNetworking
Install-Module xComputerManagement
 
```
Before executing the Powershell DSC script , please create a Data.psd1 in the same folder than the script BasicConfiguration.ps1 file like this example : 

```
@{
    AllNodes = @(

        @{
            NodeName    = "localhost"
            Ipaddress   = "192.168.17.3/24"
            Gateway     = "192.168.17.2"
            Dnsserver   = "192.168.17.2"
            Name        = "WIN2016"
            
        }
    )
}
```
## Options availables 
Please find below the list of available options

Option | example | Description | Mandatory
--- | --- | --- | --- 
NodeName | "localhost" | Targeted server's resolved name | YES
Ipaddress | "192.168.17.3/24" | Ip address | YES
Gateway | "192.168.17.2" | Ip address gateway | YES
Dnsserver | "192.168.17.2" | DNS server ip address | YES
Name |"WIN2016" | New name server | YES

## How to use it ? 

Like all Powershell DSC file you need to compile it : 
```Powershell
#From the folder where the script and the data script are

.\BasicConfiguration

```
If it works, a new folder appeared with the name of the configuration : ```BasicConfiguration``` with a .mof file inside

Then you can use the Powershell-DSC command to configure the server : 
```Powershell
Start-DscConfiguration -Path .\BasicConfiguration\ -Credential (Get-Credential)
```
It's finished ! 
