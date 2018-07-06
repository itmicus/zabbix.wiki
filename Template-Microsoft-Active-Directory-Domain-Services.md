Monitoring Domain controller:

OS and Hardware - template os windows active

AD performance - wmi.get

AD services: "ADWS","BITS","CertPropSvc","CryptSvc","Dfs","DFSR","DNS","Dnscache","eventlog","gpsvc","kdc","LanmanServer","LanmanWorkstation","Netlogon","NTDS","NtFrs","RpcEptMapper","RpcSs","SamSs","W32Time"

DNS
Checks the SRV DNS records for _ldap.tcp.domainname and _kerberos.tcp.domainname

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
