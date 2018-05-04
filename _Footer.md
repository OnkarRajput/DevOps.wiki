
# How to Install Puppet Master and Client on Ubuntu 16.04

# 192.168.122.200 puppet-server    
# 192.168.122.199 puppet-agent1
# 192.168.122.45 puppet-agent2


## puppet Server Side 
# sudo nano /etc/hosts

192.168.122.200 puppet-server  
  
192.168.122.199 puppet-agent1

192.168.122.45 puppet-agent2


# Install Puppet


# ubuntu@ubuntu:~$ wget https://apt.puppetlabs.com/puppetlabs-release-pc1-xenial.deb
--2018-05-04 12:27:08--  https://apt.puppetlabs.com/puppetlabs-release-pc1-xenial.deb
Resolving apt.puppetlabs.com (apt.puppetlabs.com)... 13.33.170.126, 13.33.170.5, 13.33.170.27, ...
Connecting to apt.puppetlabs.com (apt.puppetlabs.com)|13.33.170.126|:443... failed: No route to host.
Connecting to apt.puppetlabs.com (apt.puppetlabs.com)|13.33.170.5|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 13662 (13K) [application/x-debian-package]
Saving to: ‘puppetlabs-release-pc1-xenial.deb’

puppetlabs-release-pc1-xenial.deb   100%[==================================================================>]  13.34K  --.-KB/s    in 0s      

2018-05-04 12:27:10 (106 MB/s) - ‘puppetlabs-release-pc1-xenial.deb’ saved [13662/13662]

# ubuntu@ubuntu:~$ sudo dpkg -i puppetlabs-release-pc1-xenial.deb
[sudo] password for ubuntu: 
Sorry, try again.
[sudo] password for ubuntu: 
Selecting previously unselected package puppetlabs-release-pc1.
(Reading database ... 60028 files and directories currently installed.)
Preparing to unpack puppetlabs-release-pc1-xenial.deb ...
Unpacking puppetlabs-release-pc1 (1.1.0-2xenial) ...
Setting up puppetlabs-release-pc1 (1.1.0-2xenial) ...
ubuntu@ubuntu:~$ sudo apt-get install puppetserver -y
Reading package lists... Done
Building dependency tree       
Reading state information... Done
E: Unable to locate package puppetserver
ubuntu@ubuntu:~$ sudo apt-get update
Hit:1 http://security.ubuntu.com/ubuntu xenial-security InRelease
Hit:2 http://us.archive.ubuntu.com/ubuntu xenial InRelease                                           
Hit:3 http://us.archive.ubuntu.com/ubuntu xenial-updates InRelease                                   
Ign:4 http://apt.puppetlabs.com xenial InRelease                        
Get:5 http://apt.puppetlabs.com xenial Release [57.5 kB]
Hit:6 http://us.archive.ubuntu.com/ubuntu xenial-backports InRelease
Get:7 http://apt.puppetlabs.com xenial Release.gpg [836 B]  
Get:8 http://apt.puppetlabs.com xenial/PC1 amd64 Packages [19.3 kB]
Get:9 http://apt.puppetlabs.com xenial/PC1 i386 Packages [17.1 kB]
Get:10 http://apt.puppetlabs.com xenial/PC1 all Packages [8,432 B]
Fetched 103 kB in 1s (68.5 kB/s)                            
Reading package lists... Done
# ubuntu@ubuntu:~$ sudo apt-get install puppetserver -y
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  ca-certificates-java fontconfig-config fonts-dejavu-core java-common libavahi-client3 libavahi-common-data libavahi-common3 libcups2
  libfontconfig1 libjpeg-turbo8 libjpeg8 liblcms2-2 libnspr4 libnss3 libnss3-nssdb libpcsclite1 libxi6 libxrender1 libxtst6
  openjdk-8-jre-headless puppet-agent x11-common
Suggested packages:
  default-jre cups-common liblcms2-utils pcscd libnss-mdns fonts-dejavu-extra fonts-ipafont-gothic fonts-ipafont-mincho fonts-wqy-microhei
  fonts-wqy-zenhei fonts-indic
The following NEW packages will be installed:
  ca-certificates-java fontconfig-config fonts-dejavu-core java-common libavahi-client3 libavahi-common-data libavahi-common3 libcups2
  libfontconfig1 libjpeg-turbo8 libjpeg8 liblcms2-2 libnspr4 libnss3 libnss3-nssdb libpcsclite1 libxi6 libxrender1 libxtst6
  openjdk-8-jre-headless puppet-agent puppetserver x11-common
0 upgraded, 23 newly installed, 0 to remove and 59 not upgraded.
Need to get 80.8 MB of archives.
After this operation, 247 MB of additional disk space will be used.
Get:1 http://apt.puppetlabs.com xenial/PC1 amd64 puppet-agent amd64 1.10.12-1xenial [16.2 MB]
Get:2 http://us.archive.ubuntu.com/ubuntu xenial/main amd64 libjpeg-turbo8 amd64 1.4.2-0ubuntu3 [111 kB]
Get:3 http://us.archive.ubuntu.com/ubuntu xenial/main amd64 liblcms2-2 amd64 2.6-3ubuntu2 [137 kB]
Get:4 http://us.archive.ubuntu.com/ubuntu xenial/main amd64 x11-common all 1:7.7+13ubuntu3 [22.4 kB]
Get:5 http://us.archive.ubuntu.com/ubuntu xenial/main amd64 libxtst6 amd64 2:1.2.2-1 [14.1 kB]
Get:6 http://us.archive.ubuntu.com/ubuntu xenial/main amd64 java-common all 0.56ubuntu2 [7,742 B]
Get:7 http://us.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libavahi-common-data amd64 0.6.32~rc+dfsg-1ubuntu2.2 [21.5 kB]
Get:8 http://us.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libavahi-common3 amd64 0.6.32~rc+dfsg-1ubuntu2.2 [21.6 kB]
Get:9 http://us.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libavahi-client3 amd64 0.6.32~rc+dfsg-1ubuntu2.2 [25.2 kB]
Get:10 http://us.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libcups2 amd64 2.1.3-4ubuntu0.4 [197 kB]
Get:11 http://us.archive.ubuntu.com/ubuntu xenial/main amd64 libjpeg8 amd64 8c-2ubuntu8 [2,194 B]
Get:12 http://us.archive.ubuntu.com/ubuntu xenial/main amd64 fonts-dejavu-core all 2.35-1 [1,039 kB]
Get:13 http://us.archive.ubuntu.com/ubuntu xenial-updates/main amd64 fontconfig-config all 2.11.94-0ubuntu1.1 [49.9 kB]                       
Get:14 http://us.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libfontconfig1 amd64 2.11.94-0ubuntu1.1 [131 kB]                         
Get:15 http://us.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libnspr4 amd64 2:4.13.1-0ubuntu0.16.04.1 [112 kB]                        
Get:16 http://us.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libnss3-nssdb all 2:3.28.4-0ubuntu0.16.04.3 [10.6 kB]                    
Get:17 http://us.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libnss3 amd64 2:3.28.4-0ubuntu0.16.04.3 [1,148 kB]                       
Get:18 http://us.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libpcsclite1 amd64 1.8.14-1ubuntu1.16.04.1 [21.4 kB]                     
Get:19 http://us.archive.ubuntu.com/ubuntu xenial/main amd64 libxi6 amd64 2:1.7.6-1 [28.6 kB]                                                 
Get:20 http://us.archive.ubuntu.com/ubuntu xenial/main amd64 libxrender1 amd64 1:0.9.9-0ubuntu1 [18.5 kB]                                     
Get:21 http://us.archive.ubuntu.com/ubuntu xenial-updates/main amd64 openjdk-8-jre-headless amd64 8u162-b12-0ubuntu0.16.04.2 [27.0 MB]        
Get:22 http://us.archive.ubuntu.com/ubuntu xenial-updates/main amd64 ca-certificates-java all 20160321ubuntu1 [12.5 kB]                       
Get:23 http://apt.puppetlabs.com xenial/PC1 amd64 puppetserver all 2.8.1-1puppetlabs1 [34.5 MB]                                               
Fetched 80.8 MB in 5min 37s (240 kB/s)                                                                                                         
Selecting previously unselected package libjpeg-turbo8:amd64.
(Reading database ... 60033 files and directories currently installed.)
Preparing to unpack .../libjpeg-turbo8_1.4.2-0ubuntu3_amd64.deb ...
Unpacking libjpeg-turbo8:amd64 (1.4.2-0ubuntu3) ...
Selecting previously unselected package liblcms2-2:amd64.
Preparing to unpack .../liblcms2-2_2.6-3ubuntu2_amd64.deb ...
Unpacking liblcms2-2:amd64 (2.6-3ubuntu2) ...
Selecting previously unselected package x11-common.
Preparing to unpack .../x11-common_1%3a7.7+13ubuntu3_all.deb ...
Unpacking x11-common (1:7.7+13ubuntu3) ...
Selecting previously unselected package libxtst6:amd64.
Preparing to unpack .../libxtst6_2%3a1.2.2-1_amd64.deb ...
Unpacking libxtst6:amd64 (2:1.2.2-1) ...
Selecting previously unselected package java-common.
Preparing to unpack .../java-common_0.56ubuntu2_all.deb ...
Unpacking java-common (0.56ubuntu2) ...
Selecting previously unselected package libavahi-common-data:amd64.
Preparing to unpack .../libavahi-common-data_0.6.32~rc+dfsg-1ubuntu2.2_amd64.deb ...
Unpacking libavahi-common-data:amd64 (0.6.32~rc+dfsg-1ubuntu2.2) ...
Selecting previously unselected package libavahi-common3:amd64.
Preparing to unpack .../libavahi-common3_0.6.32~rc+dfsg-1ubuntu2.2_amd64.deb ...
Unpacking libavahi-common3:amd64 (0.6.32~rc+dfsg-1ubuntu2.2) ...
Selecting previously unselected package libavahi-client3:amd64.
Preparing to unpack .../libavahi-client3_0.6.32~rc+dfsg-1ubuntu2.2_amd64.deb ...
Unpacking libavahi-client3:amd64 (0.6.32~rc+dfsg-1ubuntu2.2) ...
Selecting previously unselected package libcups2:amd64.
Preparing to unpack .../libcups2_2.1.3-4ubuntu0.4_amd64.deb ...
Unpacking libcups2:amd64 (2.1.3-4ubuntu0.4) ...
Selecting previously unselected package libjpeg8:amd64.
Preparing to unpack .../libjpeg8_8c-2ubuntu8_amd64.deb ...
Unpacking libjpeg8:amd64 (8c-2ubuntu8) ...
Selecting previously unselected package fonts-dejavu-core.
Preparing to unpack .../fonts-dejavu-core_2.35-1_all.deb ...
Unpacking fonts-dejavu-core (2.35-1) ...
Selecting previously unselected package fontconfig-config.
Preparing to unpack .../fontconfig-config_2.11.94-0ubuntu1.1_all.deb ...
Unpacking fontconfig-config (2.11.94-0ubuntu1.1) ...
Selecting previously unselected package libfontconfig1:amd64.
Preparing to unpack .../libfontconfig1_2.11.94-0ubuntu1.1_amd64.deb ...
Unpacking libfontconfig1:amd64 (2.11.94-0ubuntu1.1) ...
Selecting previously unselected package libnspr4:amd64.
Preparing to unpack .../libnspr4_2%3a4.13.1-0ubuntu0.16.04.1_amd64.deb ...
Unpacking libnspr4:amd64 (2:4.13.1-0ubuntu0.16.04.1) ...
Selecting previously unselected package libnss3-nssdb.
Preparing to unpack .../libnss3-nssdb_2%3a3.28.4-0ubuntu0.16.04.3_all.deb ...
Unpacking libnss3-nssdb (2:3.28.4-0ubuntu0.16.04.3) ...
Selecting previously unselected package libnss3:amd64.
Preparing to unpack .../libnss3_2%3a3.28.4-0ubuntu0.16.04.3_amd64.deb ...
Unpacking libnss3:amd64 (2:3.28.4-0ubuntu0.16.04.3) ...
Selecting previously unselected package libpcsclite1:amd64.
Preparing to unpack .../libpcsclite1_1.8.14-1ubuntu1.16.04.1_amd64.deb ...
Unpacking libpcsclite1:amd64 (1.8.14-1ubuntu1.16.04.1) ...
Selecting previously unselected package libxi6:amd64.
Preparing to unpack .../libxi6_2%3a1.7.6-1_amd64.deb ...
Unpacking libxi6:amd64 (2:1.7.6-1) ...
Selecting previously unselected package libxrender1:amd64.
Preparing to unpack .../libxrender1_1%3a0.9.9-0ubuntu1_amd64.deb ...
Unpacking libxrender1:amd64 (1:0.9.9-0ubuntu1) ...
Selecting previously unselected package openjdk-8-jre-headless:amd64.
Preparing to unpack .../openjdk-8-jre-headless_8u162-b12-0ubuntu0.16.04.2_amd64.deb ...
Unpacking openjdk-8-jre-headless:amd64 (8u162-b12-0ubuntu0.16.04.2) ...
Selecting previously unselected package ca-certificates-java.
Preparing to unpack .../ca-certificates-java_20160321ubuntu1_all.deb ...
Unpacking ca-certificates-java (20160321ubuntu1) ...
Selecting previously unselected package puppet-agent.
Preparing to unpack .../puppet-agent_1.10.12-1xenial_amd64.deb ...
Unpacking puppet-agent (1.10.12-1xenial) ...
Selecting previously unselected package puppetserver.
Preparing to unpack .../puppetserver_2.8.1-1puppetlabs1_all.deb ...
Unpacking puppetserver (2.8.1-1puppetlabs1) ...
Processing triggers for libc-bin (2.23-0ubuntu10) ...
Processing triggers for systemd (229-4ubuntu21.1) ...
Processing triggers for ureadahead (0.100.0-19) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for ca-certificates (20170717~16.04.1) ...
Updating certificates in /etc/ssl/certs...
0 added, 0 removed; done.
Running hooks in /etc/ca-certificates/update.d...
done.
Setting up libjpeg-turbo8:amd64 (1.4.2-0ubuntu3) ...
Setting up liblcms2-2:amd64 (2.6-3ubuntu2) ...
Setting up x11-common (1:7.7+13ubuntu3) ...
update-rc.d: warning: start and stop actions are no longer supported; falling back to defaults
Setting up libxtst6:amd64 (2:1.2.2-1) ...
Setting up java-common (0.56ubuntu2) ...
Setting up libavahi-common-data:amd64 (0.6.32~rc+dfsg-1ubuntu2.2) ...
Setting up libavahi-common3:amd64 (0.6.32~rc+dfsg-1ubuntu2.2) ...
Setting up libavahi-client3:amd64 (0.6.32~rc+dfsg-1ubuntu2.2) ...
Setting up libcups2:amd64 (2.1.3-4ubuntu0.4) ...
Setting up libjpeg8:amd64 (8c-2ubuntu8) ...
Setting up fonts-dejavu-core (2.35-1) ...
Setting up fontconfig-config (2.11.94-0ubuntu1.1) ...
Setting up libfontconfig1:amd64 (2.11.94-0ubuntu1.1) ...
Setting up libnspr4:amd64 (2:4.13.1-0ubuntu0.16.04.1) ...
Setting up libpcsclite1:amd64 (1.8.14-1ubuntu1.16.04.1) ...
Setting up libxi6:amd64 (2:1.7.6-1) ...
Setting up libxrender1:amd64 (1:0.9.9-0ubuntu1) ...
Setting up puppet-agent (1.10.12-1xenial) ...
Created symlink from /etc/systemd/system/multi-user.target.wants/puppet.service to /lib/systemd/system/puppet.service.
Created symlink from /etc/systemd/system/multi-user.target.wants/mcollective.service to /lib/systemd/system/mcollective.service.
Created symlink from /etc/systemd/system/multi-user.target.wants/pxp-agent.service to /lib/systemd/system/pxp-agent.service.
Removed symlink /etc/systemd/system/multi-user.target.wants/pxp-agent.service.
Setting up libnss3-nssdb (2:3.28.4-0ubuntu0.16.04.3) ...
Setting up libnss3:amd64 (2:3.28.4-0ubuntu0.16.04.3) ...
Setting up openjdk-8-jre-headless:amd64 (8u162-b12-0ubuntu0.16.04.2) ...
update-alternatives: using /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/rmid to provide /usr/bin/rmid (rmid) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java to provide /usr/bin/java (java) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/keytool to provide /usr/bin/keytool (keytool) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/jjs to provide /usr/bin/jjs (jjs) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/pack200 to provide /usr/bin/pack200 (pack200) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/rmiregistry to provide /usr/bin/rmiregistry (rmiregistry) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/unpack200 to provide /usr/bin/unpack200 (unpack200) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/orbd to provide /usr/bin/orbd (orbd) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/servertool to provide /usr/bin/servertool (servertool) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/tnameserv to provide /usr/bin/tnameserv (tnameserv) in auto mode
update-alternatives: using /usr/lib/jvm/java-8-openjdk-amd64/jre/lib/jexec to provide /usr/bin/jexec (jexec) in auto mode
Setting up ca-certificates-java (20160321ubuntu1) ...
Adding debian:Certigna.pem
Adding debian:TUBITAK_Kamu_SM_SSL_Kok_Sertifikasi_-_Surum_1.pem
Adding debian:PSCProcert.pem
Adding debian:Certum_Trusted_Network_CA.pem
Adding debian:Comodo_AAA_Services_root.pem
Adding debian:QuoVadis_Root_CA_3_G3.pem
Adding debian:Certplus_Root_CA_G2.pem
Adding debian:GeoTrust_Primary_Certification_Authority_-_G2.pem
Adding debian:Comodo_Secure_Services_root.pem
Adding debian:CFCA_EV_ROOT.pem
Adding debian:GeoTrust_Universal_CA_2.pem
Adding debian:GlobalSign_ECC_Root_CA_-_R4.pem
Adding debian:Starfield_Root_Certificate_Authority_-_G2.pem
Adding debian:Certum_Root_CA.pem
Adding debian:GeoTrust_Primary_Certification_Authority.pem
Adding debian:Microsec_e-Szigno_Root_CA_2009.pem
Adding debian:Network_Solutions_Certificate_Authority.pem
Adding debian:DigiCert_Assured_ID_Root_G3.pem
Adding debian:Global_Chambersign_Root_-_2008.pem
Adding debian:AddTrust_Qualified_Certificates_Root.pem
Adding debian:OpenTrust_Root_CA_G1.pem
Adding debian:COMODO_ECC_Certification_Authority.pem
Adding debian:GlobalSign_Root_CA_-_R3.pem
Adding debian:Buypass_Class_3_Root_CA.pem
Adding debian:Taiwan_GRCA.pem
Adding debian:AddTrust_Low-Value_Services_Root.pem
Adding debian:SZAFIR_ROOT_CA2.pem
Adding debian:GeoTrust_Global_CA.pem
Adding debian:DigiCert_Assured_ID_Root_CA.pem
Adding debian:China_Internet_Network_Information_Center_EV_Certificates_Root.pem
Adding debian:ISRG_Root_X1.pem
Adding debian:DigiCert_Assured_ID_Root_G2.pem
Adding debian:E-Tugra_Certification_Authority.pem
Adding debian:SecureSign_RootCA11.pem
Adding debian:VeriSign_Class_3_Public_Primary_Certification_Authority_-_G5.pem
Adding debian:certSIGN_ROOT_CA.pem
Adding debian:Security_Communication_EV_RootCA1.pem
Adding debian:Trustis_FPS_Root_CA.pem
Adding debian:USERTrust_RSA_Certification_Authority.pem
Adding debian:Deutsche_Telekom_Root_CA_2.pem
Adding debian:Autoridad_de_Certificacion_Firmaprofesional_CIF_A62634068.pem
Adding debian:Starfield_Services_Root_Certificate_Authority_-_G2.pem
Adding debian:D-TRUST_Root_Class_3_CA_2_EV_2009.pem
Adding debian:USERTrust_ECC_Certification_Authority.pem
Adding debian:QuoVadis_Root_CA_3.pem
Adding debian:T-TeleSec_GlobalRoot_Class_2.pem
Adding debian:Swisscom_Root_CA_2.pem
Adding debian:GeoTrust_Universal_CA.pem
Adding debian:Security_Communication_Root_CA.pem
Adding debian:Camerfirma_Global_Chambersign_Root.pem
Adding debian:Swisscom_Root_EV_CA_2.pem
Adding debian:QuoVadis_Root_CA_2_G3.pem
Adding debian:thawte_Primary_Root_CA.pem
Adding debian:Verisign_Class_3_Public_Primary_Certification_Authority_-_G3.pem
Adding debian:QuoVadis_Root_CA_1_G3.pem
Adding debian:Hellenic_Academic_and_Research_Institutions_ECC_RootCA_2015.pem
Adding debian:VeriSign_Class_3_Public_Primary_Certification_Authority_-_G4.pem
Adding debian:Entrust_Root_Certification_Authority.pem
Adding debian:DST_Root_CA_X3.pem
Adding debian:Comodo_Trusted_Services_root.pem
Adding debian:SecureTrust_CA.pem
Adding debian:SwissSign_Silver_CA_-_G2.pem
Adding debian:Visa_eCommerce_Root.pem
Adding debian:DigiCert_Global_Root_G2.pem
Adding debian:DigiCert_Global_Root_CA.pem
Adding debian:Izenpe.com.pem
Adding debian:NetLock_Arany_=Class_Gold=_Főtanúsítvány.pem
Adding debian:AffirmTrust_Premium.pem
Adding debian:Certinomis_-_Root_CA.pem
Adding debian:UTN_USERFirst_Hardware_Root_CA.pem
Adding debian:Hellenic_Academic_and_Research_Institutions_RootCA_2011.pem
Adding debian:LuxTrust_Global_Root_2.pem
Adding debian:CA_Disig_Root_R1.pem
Adding debian:Go_Daddy_Root_Certificate_Authority_-_G2.pem
Adding debian:Camerfirma_Chambers_of_Commerce_Root.pem
Adding debian:Certinomis_-_Autorité_Racine.pem
Adding debian:AffirmTrust_Networking.pem
Adding debian:TeliaSonera_Root_CA_v1.pem
Adding debian:COMODO_RSA_Certification_Authority.pem
Adding debian:AddTrust_Public_Services_Root.pem
Adding debian:GlobalSign_Root_CA_-_R2.pem
Adding debian:DST_ACES_CA_X6.pem
Adding debian:OpenTrust_Root_CA_G3.pem
Adding debian:Amazon_Root_CA_2.pem
Adding debian:Secure_Global_CA.pem
Adding debian:CA_Disig_Root_R2.pem
Adding debian:Baltimore_CyberTrust_Root.pem
Adding debian:Amazon_Root_CA_1.pem
Adding debian:GeoTrust_Global_CA_2.pem
Adding debian:DigiCert_Trusted_Root_G4.pem
Adding debian:DigiCert_High_Assurance_EV_Root_CA.pem
Adding debian:GlobalSign_Root_CA.pem
Adding debian:Cybertrust_Global_Root.pem
Adding debian:Certum_Trusted_Network_CA_2.pem
Adding debian:EC-ACC.pem
Adding debian:IdenTrust_Public_Sector_Root_CA_1.pem
Adding debian:TÜRKTRUST_Elektronik_Sertifika_Hizmet_Sağlayıcısı_H5.pem
Adding debian:OISTE_WISeKey_Global_Root_GA_CA.pem
Adding debian:Chambers_of_Commerce_Root_-_2008.pem
Adding debian:Sonera_Class_2_Root_CA.pem
Adding debian:Hellenic_Academic_and_Research_Institutions_RootCA_2015.pem
Adding debian:Swisscom_Root_CA_1.pem
Adding debian:TURKTRUST_Certificate_Services_Provider_Root_2007.pem
Adding debian:TÜBİTAK_UEKAE_Kök_Sertifika_Hizmet_Sağlayıcısı_-_Sürüm_3.pem
Adding debian:OISTE_WISeKey_Global_Root_GB_CA.pem
Adding debian:Security_Communication_RootCA2.pem
Adding debian:CNNIC_ROOT.pem
Adding debian:AC_RAIZ_FNMT-RCM.pem
Adding debian:Staat_der_Nederlanden_EV_Root_CA.pem
Adding debian:Hongkong_Post_Root_CA_1.pem
Adding debian:ePKI_Root_Certification_Authority.pem
Adding debian:AddTrust_External_Root.pem
Adding debian:ACCVRAIZ1.pem
Adding debian:QuoVadis_Root_CA.pem
Adding debian:Entrust_Root_Certification_Authority_-_G2.pem
Adding debian:SwissSign_Gold_CA_-_G2.pem
Adding debian:thawte_Primary_Root_CA_-_G3.pem
Adding debian:Go_Daddy_Class_2_CA.pem
Adding debian:Actalis_Authentication_Root_CA.pem
Adding debian:IdenTrust_Commercial_Root_CA_1.pem
Adding debian:DigiCert_Global_Root_G3.pem
Adding debian:TWCA_Root_Certification_Authority.pem
Adding debian:Certplus_Class_2_Primary_CA.pem
Adding debian:Amazon_Root_CA_4.pem
Adding debian:Staat_der_Nederlanden_Root_CA_-_G2.pem
Adding debian:Staat_der_Nederlanden_Root_CA_-_G3.pem
Adding debian:Certplus_Root_CA_G1.pem
Adding debian:AffirmTrust_Premium_ECC.pem
Adding debian:D-TRUST_Root_Class_3_CA_2_2009.pem
Adding debian:thawte_Primary_Root_CA_-_G2.pem
Adding debian:TWCA_Global_Root_CA.pem
Adding debian:Starfield_Class_2_CA.pem
Adding debian:Entrust.net_Premium_2048_Secure_Server_CA.pem
Adding debian:Buypass_Class_2_Root_CA.pem
Adding debian:EE_Certification_Centre_Root_CA.pem
Adding debian:OpenTrust_Root_CA_G2.pem
Adding debian:VeriSign_Universal_Root_Certification_Authority.pem
Adding debian:AffirmTrust_Commercial.pem
Adding debian:Atos_TrustedRoot_2011.pem
Adding debian:QuoVadis_Root_CA_2.pem
Adding debian:COMODO_Certification_Authority.pem
Adding debian:Entrust_Root_Certification_Authority_-_EC1.pem
Adding debian:GeoTrust_Primary_Certification_Authority_-_G3.pem
Adding debian:Amazon_Root_CA_3.pem
Adding debian:XRamp_Global_CA_Root.pem
Adding debian:T-TeleSec_GlobalRoot_Class_3.pem
Adding debian:GlobalSign_ECC_Root_CA_-_R5.pem
Adding debian:ACEDICOM_Root.pem
done.
Setting up puppetserver (2.8.1-1puppetlabs1) ...
usermod: no changes
Processing triggers for libc-bin (2.23-0ubuntu10) ...
Processing triggers for systemd (229-4ubuntu21.1) ...
Processing triggers for ureadahead (0.100.0-19) ...
Processing triggers for ca-certificates (20170717~16.04.1) ...
Updating certificates in /etc/ssl/certs...
0 added, 0 removed; done.
Running hooks in /etc/ca-certificates/update.d...

done.
done.

# ubuntu@ubuntu:~$ sudo vim /etc/hosts
# ubuntu@ubuntu:~$ sudo vim /etc/default/puppetserver
#JAVA_ARGS="-Xms2g -Xmx2g -XX:MaxPermSize=256m" 
JAVA_ARGS="-Xms512m -Xmx512m" 

# ubuntu@ubuntu:~$ sudo systemctl start puppetserver
# ubuntu@ubuntu:~$ sudo systemctl enable puppetserver
Synchronizing state of puppetserver.service with SysV init with /lib/systemd/systemd-sysv-install...
Executing /lib/systemd/systemd-sysv-install enable puppetserver
ubuntu@ubuntu:~$ sudo systemctl status puppetserver
● puppetserver.service - puppetserver Service
   Loaded: loaded (/lib/systemd/system/puppetserver.service; enabled; vendor preset: enabled)
   Active: active (running) since Fri 2018-05-04 12:43:10 IST; 10s ago
 Main PID: 4622 (java)
   CGroup: /system.slice/puppetserver.service
           └─4622 /usr/bin/java -Xms512m -Xmx512m -Djava.security.egd=/dev/urandom -XX:OnOutOfMemoryError=kill -9 %p -cp /opt/puppetlabs/server

May 04 12:41:56 ubuntu systemd[1]: Starting puppetserver Service...
May 04 12:43:10 ubuntu systemd[1]: Started puppetserver Service.
lines 1-9/9 (END)


# Agent1 client side

## puppet Server Side 
# sudo nano /etc/hosts

 
192.168.122.199 puppet-agent1

192.168.122.45 puppet-agent2

192.168.122.200 puppet-server   

# Install Puppet

# ubuntu@ubuntu:~$ wget https://apt.puppetlabs.com/puppetlabs-release-pc1-xenial.deb
--2018-05-04 12:27:08--  https://apt.puppetlabs.com/puppetlabs-release-pc1-xenial.deb
Resolving apt.puppetlabs.com (apt.puppetlabs.com)... 13.33.170.126, 13.33.170.5, 13.33.170.27, ...
Connecting to apt.puppetlabs.com (apt.puppetlabs.com)|13.33.170.126|:443... failed: No route to host.
Connecting to apt.puppetlabs.com (apt.puppetlabs.com)|13.33.170.5|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 13662 (13K) [application/x-debian-package]
Saving to: ‘puppetlabs-release-pc1-xenial.deb’

puppetlabs-release-pc1-xenial.deb   100%[==================================================================>]  13.34K  --.-KB/s    in 0s      

2018-05-04 12:27:10 (106 MB/s) - ‘puppetlabs-release-pc1-xenial.deb’ saved [13662/13662]

# ubuntu@ubuntu:~$ sudo dpkg -i puppetlabs-release-pc1-xenial.deb
[sudo] password for ubuntu: 
Selecting previously unselected package puppetlabs-release-pc1.
(Reading database ... 60028 files and directories currently installed.)
Preparing to unpack puppetlabs-release-pc1-xenial.deb ...
Unpacking puppetlabs-release-pc1 (1.1.0-2xenial) ...
Setting up puppetlabs-release-pc1 (1.1.0-2xenial) ...
ubuntu@ubuntu:~$ sudo apt-get install puppet-agent -y


==you will need to edit the puppet configuration file and set puppet master information
# sudo vim /etc/puppetlabs/puppet/puppet.conf

[main]
certname = puppet-agent1
server = puppet-server
environment = production


# sudo systemctl start puppet
# sudo systemctl enable puppet


# Puppet server side
===Puppet server, list all unsigned certificate requests with the following command

# ubuntu@ubuntu:~$ sudo /opt/puppetlabs/bin/puppet cert list
  "puppet-agent1" (SHA256) E0:DF:81:C3:45:87:C4:D5:F4:27:B2:09:2C:AB:1E:4C:4E:F6:36:7B:80:FA:48:AF:DE:82:9A:BB:F4:23:4C:1B
  "puppet-agent2" (SHA256) 9D:3B:C6:51:B1:DC:0E:C4:8B:DC:36:E5:A3:9B:79:C0:55:C0:59:6A:EB:FE:19:A0:83:15:8F:01:4F:AF:C1:B9

==Next, sign a certificate request using the following command:
# ubuntu@ubuntu:~$ sudo /opt/puppetlabs/bin/puppet cert sign puppet-agent1
Signing Certificate Request for:
  "puppet-agent1" (SHA256) E0:DF:81:C3:45:87:C4:D5:F4:27:B2:09:2C:AB:1E:4C:4E:F6:36:7B:80:FA:48:AF:DE:82:9A:BB:F4:23:4C:1B
Notice: Signed certificate request for puppet-agent1
Notice: Removing file Puppet::SSL::CertificateRequest puppet-agent1 at '/etc/puppetlabs/puppet/ssl/ca/requests/puppet-agent1.pem'

# ubuntu@ubuntu:~$ sudo /opt/puppetlabs/bin/puppet cert sign puppet-agent2
Signing Certificate Request for:
  "puppet-agent2" (SHA256) 9D:3B:C6:51:B1:DC:0E:C4:8B:DC:36:E5:A3:9B:79:C0:55:C0:59:6A:EB:FE:19:A0:83:15:8F:01:4F:AF:C1:B9
Notice: Signed certificate request for puppet-agent2
Notice: Removing file Puppet::SSL::CertificateRequest puppet-agent2 at '/etc/puppetlabs/puppet/ssl/ca/requests/puppet-agent2.pem'

==The Puppet Master server is now able to communicate and control the Agent node. If you want to sign certificate request of multiple nodes at once, then run the following command:

# ubuntu@ubuntu:~$ sudo /opt/puppetlabs/bin/puppet cert sign --all
Error: No waiting certificate requests to sign



## puppet cliet side agent1

==Once the Puppet master has signed your Puppet Agent certificate, run the following command on Puppet Agent node to test it:

## sudo /opt/puppetlabs/bin/puppet agent --test
Info: Using configured environment 'production'
Info: Retrieving pluginfacts
Info: Retrieving plugin
Info: Caching catalog for puppet-agent1
Info: Applying configuration version '1525419213'
Info: Creating state file /opt/puppetlabs/puppet/cache/state/state.yaml
Notice: Applied catalog in 0.17 seconds


## Puppet Server Side 

===On the Puppet master node, run the following command to install the puppetlabs-apache module:

# ubuntu@puppet-server:~$ sudo /opt/puppetlabs/bin/puppet module install puppetlabs-apache
[sudo] password for ubuntu: 
Notice: Preparing to install into /etc/puppetlabs/code/environments/production/modules ...
Notice: Downloading from https://forgeapi.puppet.com ...
Notice: Installing -- do not interrupt ...
/etc/puppetlabs/code/environments/production/modules
└─┬ puppetlabs-apache (v3.1.0)
  ├── puppetlabs-concat (v4.2.1)
  └── puppetlabs-stdlib (v4.25.1)

==Next, create a manifest file on the Puppet master with the following command:
# ubuntu@puppet-server:~$ sudo vim  /etc/puppetlabs/code/environments/production/

node 'puppet-agent1' {
  class { 'apache': }             # use apache module
  apache::vhost { 'localhost':  # define vhost resource
    port    => '80',
    docroot => '/var/www/html'
  }
}


# Goes to agent1 client side to install apache2
==Now, on the Agent node, run the following command to retrieve all the configuration from manifest file:
# sudo /opt/puppetlabs/bin/puppet agent --test

Notice: /Stage[main]/Apache/Apache::Vhost[default]/File[15-default.conf symlink]/ensure: created
Info: /Stage[main]/Apache/Apache::Vhost[default]/File[15-default.conf symlink]: Scheduling refresh of Class[Apache::Service]
Notice: /Stage[main]/Main/Node[puppet-agent1]/Apache::Vhost[localhost]/Concat[25-localhost.conf]/File[/etc/apache2/sites-available/25-localhost.conf]/ensure: defined content as '{md5}05a8b8c6772009021086814bdf8c985e'
Info: Concat[25-localhost.conf]: Scheduling refresh of Class[Apache::Service]
Notice: /Stage[main]/Main/Node[puppet-agent1]/Apache::Vhost[localhost]/File[25-localhost.conf symlink]/ensure: created
Info: /Stage[main]/Main/Node[puppet-agent1]/Apache::Vhost[localhost]/File[25-localhost.conf symlink]: Scheduling refresh of Class[Apache::Service]
Info: Class[Apache::Service]: Scheduling refresh of Service[httpd]
Notice: /Stage[main]/Apache::Service/Service[httpd]: Triggered 'refresh' from 1 events
Notice: Applied catalog in 54.27 seconds







