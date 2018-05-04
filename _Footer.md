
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







