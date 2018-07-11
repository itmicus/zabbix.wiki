Monitoring Domain controller:

OS and Hardware - template os windows active

AD performance - wmi.get

AD services: "ADWS","BITS","CertPropSvc","CryptSvc","Dfs","DFSR","DNS","Dnscache","eventlog","gpsvc","kdc","LanmanServer","LanmanWorkstation","Netlogon","NTDS","NtFrs","RpcEptMapper","RpcSs","SamSs","W32Time"

DNS
Checks the SRV DNS records for
_ldap.tcp.domainname 
_kerberos.tcp.domainname

1. PDC

SRV

_ldap._tcp.pdc._msdcs.<DnsDomainName>

One per domain

2. GC

SRV

_ldap._tcp.gc._msdcs.<DnsForestName>

At least one per forest

3. KDC

SRV

_kerberos._tcp.dc._msdcs.<DnsDomainName>

At least one per domain

4. DC

SRV

_ldap._tcp.dc._msdcs.<DnsDomainName>

At least one per domain

 5	
A

<DomainControllerFQDN>

One per domain controller (domain controllers that have multiple IP addresses can have more than one A resource record)

6. GcIpAddress

A

gc._msdcs.<DnsForestName>

At least one per forest

7. DsaCname

CNAME

<DsaGUID>._msdcs.<DnsForestName>

One per domain controller



Runs NLTest /Query and checks the output for "Success"

Runs DCDiag -a and checks the output for "failed"

Runs RepAdmin /showrepl and checks each replication for the "Number of Failures" count being > 0

Performs a Ping against each listed DC

Tests that common AD ports respond locally: (53,88,135,139,389,445,464,636,3268,3269,9389) (Test-netconnection -ComputerName $env:COMPUTERNAME -Port $_).TcpTestSucceeded 

check fsmo roles

eventlog AD

Global Catalog
KDC - Key Distribution Center (Kerberos)
LDAP
DNS
Group Policy



 ### A list of performance metrics you should monitor are:
 Distributed File System Service
 DNS Server Service
 Filer Replication Service
 Intersite Messaging Service
 Kerberos Key Distribution Service
 Windows Time Service
 DNS Client Service
 Security Accounts Manager Service
 Server Service
 Workstation Service
 Remote Procedure Call (RPC) Service
 Net Logon Service
 LDAP Version Script
 LDAP Active Threads
 LDAP Bind Time
 LDAP Client Sessions
 Directory Service Threads in Use
 Address Book Client Sessions
 Directory Service Notify Queue Size