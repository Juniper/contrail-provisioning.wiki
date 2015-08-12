### Install and configure Redhat openstack
Redhat Openstack can be installed using RDO or RHOSP packages.

### INSTALL RHOSP5:
To provision openstack node with RHOSP5 packages, Please see below official documentation. 

https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux_OpenStack_Platform/5/html/Installation_and_Configuration_Guide/index.html

### INSTALL RDO
   To provision openstack node with RDO packages, Please see the official documentation       https://openstack.redhat.com/Quickstart. 

Below are the steps to install RDO as all-in-one openstack node used in contrail labs.

Prerequisites
Setup and Enable repo related to redhat openstack.

Install RDO:
````
yum install -y https://rdo.fedorapeople.org/rdo-release.rpm
````
Install Packstack:
````
yum install -y openstack-packstack
````
### Install all-in-one Openstack:

Step 1: 

Install  as all-in-one node using packstack
Packstack can take answers file where a service can be enabled/disabled on your preference. 
Please refer to official documentation.

packstack --allinone --mariadb-pw=juniper123 --use-epel=y

Step 2: 

Update keystone password for predictable password

Usually packstack sets up with random password and use below step to configure predictable password.

   source /root/keystonerc_admin && keystone user-password-update --pass c0ntrail123 admin

step 3: update the same password in “OS_PASSWORD” in /root/keystonerc_admin

   Openstack password needs to be updated in testbed.py. Please see Testbed section.

Step 4:  Stop nova-compute and neutron services in RDO node
    
        service openstack-nova-compute stop
        service neutron-server stop
        nova service-disable $(hostname) nova-compute

Step 5: Update nova.conf
        openstack-config --set /etc/nova/nova.conf DEFAULT network_api_class nova.network.neutronv2.api.API

        FIRST_CFGM_IP is the IP address of the first node in CFGM role defined in testbed.py
        openstack-config --set /etc/nova/nova.conf DEFAULT neutron_url http://<FIRST_CFGM_IP>:9696
        openstack-config --set /etc/nova/nova.conf DEFAULT neutron_admin_auth_url http://<KEYSTONE_IP_ADDRESS>:35357/v2.0
        openstack-config --set /etc/nova/nova.conf DEFAULT  compute_driver nova.virt.libvirt.LibvirtDriver

Step 6: Restart nova services
  ```
        service openstack-nova-api restart
        service openstack-nova-conductor restart
        service openstack-nova-scheduler restart
        service openstack-nova-consoleauth restart
````
Step 7: novncproxy_port configuration (Optional)

 Contrail uses port 5999 for novncproxy_port. 
If the same port is preferred for any openstack node, update  novncproxy_port as below

        openstack-config --set /etc/nova/nova.conf DEFAULT  novncproxy_port 5999
        service openstack-nova-novncproxy restart

**Install contrail-install-packages and setup fabric**
***

### Repo

Contrail packages depends on a bunch of thirdparty packages. 
They’re not packaged in contrail-install-packages package. 
However it’ll get downloaded and installed if respective repos are already enabled in the nodes. 

For registering and subscription manager: https://access.redhat.com/solutions/253273

For enabling epel repos, respective epel packages may need to be installed, 

please see https://fedoraproject.org/wiki/EPEL

### 

Step 1:

Copy contrail-install-packages to /root/ of first CFGM Node. 
First CFGM node is the first node defined in env.roledefs[‘cfgm’] roles in testbed.py

Step 2:
```
     Install contrail-install-packages
     yum --disablerepo=* localinstall <package file>
````
Step 3:
````
     Setup contrail_install_repo and Install fabric-utils

     cd /opt/contrail/contrail_packages/

    ./setup.sh
````
Step 4:

Create testbed.py in testbeds directory with host details 
under different contrail roles.

     cd /opt/contrail/utils/fabfile/testbeds/

Example testbed.py are available in the same directory

#### Update Testbed.py

Since Openstack node is not provisioned using contrail fabric-utils, 
below settings needs to be updated in testbed.py to make contrail 
nodes aware of Openstack node information.

Step 1:

     Update Openstack admin password in testbed.py
     Openstack admin password

     env.openstack_admin_password = 'c0ntrail123'
and
````
env.keystone = {
    'keystone_ip'   : '10.84.12.15',
    'auth_protocol' : 'http',                  #Default is http
    'auth_port'     : '35357',                 #Default is 35357
    'admin_token' : '745fbb0a9a754d9593d9c1cb5b71e770',
    'admin_user'    : 'admin',                 #Default is admin
    'admin_password': 'c0ntrail123',           #Default is contrail123
    'service_tenant': 'service',               #Default is service
    'admin_tenant'  : 'admin',                 #Default is admin
    'region_name'   : 'RegionOne',             #Default is RegionOne
    'insecure'      : 'True',                  #Default = False
}
````
Step 2:
      Update keystone_ip in testbed.py. Keystone IP address is same as Openstack IP Address
````
env.keystone = {
    'keystone_ip'   : '10.84.12.15',
    'auth_protocol' : 'http',                  #Default is http
    'auth_port'     : '35357',                 #Default is 35357
    'admin_token' : '745fbb0a9a754d9593d9c1cb5b71e770',
    'admin_user'    : 'admin',                 #Default is admin
    'admin_password': 'c0ntrail123',           #Default is contrail123
    'service_tenant': 'service',               #Default is service
    'admin_tenant'  : 'admin',                 #Default is admin
    'region_name'   : 'RegionOne',             #Default is RegionOne
    'insecure'      : 'True',                  #Default = False
}

````
Step 3:
       Update admin_token in testbed.py.
       admin_token is available in /etc/keystone/keystone.conf of Openstack node.
````
env.keystone = {
    'keystone_ip'   : '10.84.12.15',
    'auth_protocol' : 'http',                  #Default is http
    'auth_port'     : '35357',                 #Default is 35357
    'admin_token' : '745fbb0a9a754d9593d9c1cb5b71e770',
    'admin_user'    : 'admin',                 #Default is admin
    'admin_password': 'c0ntrail123',           #Default is contrail123
    'service_tenant': 'service',               #Default is service
    'admin_tenant'  : 'admin',                 #Default is admin
    'region_name'   : 'RegionOne',             #Default is RegionOne
    'insecure'      : 'True',                  #Default = False
}
````
Step 4: (Optional)
      If a different keystone user or tenant for neutron service is preferred, Please update below settings.
````
env.keystone = {
    'keystone_ip'   : '10.84.12.15',
    'auth_protocol' : 'http',                  #Default is http
    'auth_port'     : '35357',                 #Default is 35357
    'admin_token' : '745fbb0a9a754d9593d9c1cb5b71e770',
    'admin_user'    : 'admin',                 #Default is admin
    'admin_password': 'c0ntrail123',           #Default is contrail123
    'service_tenant': 'service',               #Default is service
    'admin_tenant'  : 'admin',                 #Default is admin
    'region_name'   : 'RegionOne',             #Default is RegionOne
    'insecure'      : 'True',                      #Default = False
    'manage_neutron': 'no',       #Default = 'yes' , Does configure neutron user/role in keystone required.
}

Note: Below variables are supported from R2.20
#    'nova_password'   : 'contrail123',           #Default is the password set in admin_password
#    'neutron_password': 'contrail123',           #Default is the password set in admin_password

````
Step 5:

Update service_token in testbed.py
copy admin_token from /etc/keystone/keystone.conf of Openstack node 
and update as service_token

env.openstack = {
    'service_token' : '745fbb0a9a754d9593d9c1cb5b71e770',
    'amqp_host' : '10.84.12.15',
}	

Step 6:

     Update amqp_host in testbed.py
     Update amqp_host with the IP address of Openstack node.

env.openstack = {
    'service_token' : '745fbb0a9a754d9593d9c1cb5b71e770',
    'amqp_host' : '10.84.12.15',
}	

### Install Contrail without Openstack

**Precheck**

Make sure all nodes are reachable and properly updated in testbed.py. 
One simple way is to execute and see if it passes  fab all_command:”uname –a”

Install contrail-install-packages 

### Install contrail-install-packages on all other nodes except Openstack node

fab install_pkg_all_without_openstack:</path/to/contrail-install-packages.rpm>

### Disable iptables:

Contrail install and setup needs Iptables be permanently disabled. 
This is one of contrail’s known issues and will be addressed in later drops. 

Iptables can be disabled by using below fab tasks. Basically "fab all_command" 
executes the given command in all nodes configured in testbed.py

````
 fab all_command:"iptables --flush"
 fab all_command:"sudo service iptables stop; echo pass"
 fab all_command:"sudo service ip6tables stop; echo pass"
 fab all_command:"sudo systemctl stop firewalld; echo pass"
 fab all_command:"sudo systemctl status firewalld; echo pass"
 fab all_command:"sudo chkconfig firewalld off; echo pass"
 fab all_command:"sudo /usr/libexec/iptables/iptables.init stop; echo pass"
 fab all_command:"sudo /usr/libexec/iptables/ip6tables.init stop; echo pass"
 fab all_command:"sudo service iptables save; echo pass"
 fab all_command:"sudo service ip6tables save; echo pass"
````
### Install Contrail

Since Openstack node is setup with RDO and relevant details are updated in testbed.py, 
contrail needs to be installed without openstack. Also this task assumes 
iptables are disabled permanently in all nodes. Use below fab task,

 fab install_without_openstack

### Setup Contrail

Use below fab task to setup contrail without openstack. 
This task also assumes iptables are disabled permanently in all nodes. 

  fab setup_without_openstack

### Verify Setup
Use “contrail-status” and “openstack-status” commands to verify the setup status.

````
fab all_command:”contrail-status; echo pass”
fab all_command:”openstack-status”

````
Note:
contrail-status command will not be available in Redhat Openstack node
