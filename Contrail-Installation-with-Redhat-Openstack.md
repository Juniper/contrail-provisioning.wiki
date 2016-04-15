

### Contrail With Red Hat Enterprise Linux OpenStack Platform
***

Contrail uses Openstack services, Keystone and AMQP services from RHOSP Node. Prior to Contrail Installation/Provisioning, a RHOSP Node/VM or a list of RHOSP Nodes/VMs running openstack services including keystone, AMQP should be provisioned and services are brought up. Contrail installation takes a bunch of information like IP address, Username, Password etc about these services in testbed.py, which are explained in coming sections.

### Install and Configure RHOSP
***
Using appropriate product version from below link, Install and bring up RHOSP node. This is an upstream document hosted by RHEL. Please check for more recent documentation available from your customer portal.

https://access.redhat.com/documentation/en/red-hat-enterprise-linux-openstack-platform/

##### Update RHOSP nodes with Contrail Controller Info


###### 1. Keystonrc file

Copy or create a symlink to /root/keystonerc_admin at /etc/contrail/openstackrc

```
ln -s /root/keystonerc_admin /etc/contrail/openstackrc
```


###### 2. Networking Service

Networking service will be provided by Contrail Controller. So Disable "neutron-server" if already enabled in RHOSP nodes.

To Check Status of neutron-server:
```
service neutron-server status
```

To Disable neutron-server:
```
service neutron-server stop
```


###### 3. Update Networking Service configs in nova.conf

Since Contrail controller provides neutron services, set neutron url as below after replacing \<controller-ip\>.

\<controller-ip\> can be first Contrail Controller IP address or Contrail VIP Address in case contrail services are running in HA mode.

If RHOSP6 or Above:
```
openstack-config --set /etc/nova/nova.conf neutron url http://<controller-ip>:9696
```

If RHOSP5
```
openstack-config --set /etc/nova/nova.conf DEFAULT neutron_url http://<controller-ip>:9696
```

and setup neutron_admin_auth_url as below after replacing \<keystone-ip\> with the IP address of Keystone Server.

```
openstack-config --set /etc/nova/nova.conf DEFAULT neutron_admin_auth_url http://<keystone-ip>:35357/v2.0
```


###### 4. Update Networking Service API endpoint

Create Networking service api endpoint as given below after replacing \<controller-ip\> 
\<controller-ip\> can be first Contrail Controller IP address or Contrail VIP Address in case contrail services are running in HA mode.

```
source /etc/contrail/openstackrc;
keystone endpoint-create --region <openstack-region-name> \
                         --service neutron \
                         --publicurl <http://<controller-ip>:9696> \
                         --adminurl <http://<controller-ip>:9696> \
                         --internalurl <http://<controller-ip>:9696>
```

Networking service api endpoint could be pointing to RHOSP node if neutron-server is installed in RHOSP node. Such endpoint needs to removed prior to adding above endpoint

To List endpoints:
```
source /etc/contrail/openstackrc; keystone endpoint-list
```

To Delete an existing endpoint:

\<endpoint-id\> is the ID of the endpoint which can be seen in "keystone endpoint-list" output.

```
source /etc/contrail/openstackrc; keystone endpoint-delete <endpoint-id>
```


###### 5. Restart Services

Below services needs to be restarted for above changes to be effective.

```
service openstack-nova-api restart
service openstack-nova-conductor restart
service openstack-nova-scheduler restart
service openstack-nova-consoleauth restart
````


#### Bringup Contrail Services
***

##### Repo

Contrail packages depends on a bunch of upstream RHEL packages. These packages are hosted in RHEL repos and relevant repos needs to be enabled in the node. When contrail packages are installed, all its dependent packages are pulled from enabled RHEL repos and gets installed automatically.

Refer below RHEL links to understand how to subscribe and enable repos.

For registering and subscription manager: https://access.redhat.com/solutions/253273

Following Repos needs to be enabled to successfully install Contrail Controller.
Replace \<rhosp-version\> with RHOSP version. For example: RHOSP7/Kilo - 7.0, RHOSP6/Juno - 6.0

```
subscription-manager repos --enable=rhel-7-server-extras-rpms
subscription-manager repos --enable=rhel-7-server-optional-rpms
subscription-manager repos --enable=rhel-7-server-rpms
subscription-manager repos --enable=rhel-7-server-openstack-<rhosp-version>-rpms
```


Read Important Notes before proceeding with Contrail Installation

##### Contrail Wrapper Package Installation
Packages needed to bring up Contrail Controller are provided as a wrapper package - 

contrail-install-packages-\<release\>-\<version\>~\<sku\>.el7.noarch.rpm.

###### Install contrail-install-packages:
Copy above package into the first Contrail Controller Node. Install the package and run setup.sh.

```
yum localinstall --disablerepo=* /path/to/contrail-install-packages-\<release\>-\<version\>~\<sku\>.el7.noarch.rpm
```

###### Execute setup.sh
The setup.sh execution creates a local repo with all contrail packages under the directory ```/opt/contrail/contrail_install_repo ``` and also installs basic required packages (contrail-fabric-utils, python-fabric and contrail-setup) in the node

```
/opt/contrail/contrail_packages/setup.sh
```

##### Configure testbed.py
Configure a testbed.py at ```/opt/contrail/utils/fabfile/testbeds/testbed.py``` of the first Contrail Controller node. This testbed.py is the configuration file for contrail installation and provisioning. Example testbeds  are available in the same directory. Also See Detailed Testbed Configuration document at Juniper Techwiki. 

##### Update testbed.py
Update RHOSP related info in the testbed.py under below sections

```
#In environments where keystone is deployed outside of Contrail provisioning
#scripts , you can use the below options
#
# Note :
# "insecure" is applicable only when protocol is https
# The entries in env.keystone overrides the below options which used
# to be supported earlier :
#  service_token
#  keystone_ip
#  keystone_admin_user
#  keystone_admin_password
#  region_name
#
env.keystone = {
    'keystone_ip'     : '10.84.14.45', # IP Address of the Keystone Server (In case of Openstack Ha, provide openstack vip)
    'auth_protocol'   : 'http',        # Auth Protocol used by Keystone
    'auth_port'       : '35357',       # Auth Port used by Keystone
    'admin_token' : '45b925b65ca44a3f90b2f55e67455dc2',  # Admin Token of Keystone
    'admin_user'      : 'admin',       # Admin user name of Keystone
    'admin_password'  : 'c0ntrail123', # Password of Admin user of Keystone 
    'nova_password' : '799b7e246efd43ef', # Password of nova service 
    'neutron_password' : '48f8fdeb541a43bb', # Password of networking service 
    'service_tenant' : 'services',    # Tenant name of services like nova, neutron, glance...etc.
    'admin_tenant'    : 'admin',      # Tenant name of admin user
    'region_name'     : 'RegionOne',  # Opestack region to use. Default is RegionOne
    'insecure'        : 'False',      # Insecure option set for Keystone. Default is False
    'manage_neutron'  : 'no',         # Configure neutron user/role in keystone server. Default = 'yes' 
}

```

```
# In environments where openstack services are deployed independently
# from contrail, you can use the below options
# service_token : Common service token for for all services like nova,
#                 neutron, glance, cinder etc
# amqp_host     : IP of AMQP Server to be used in openstack
# manage_amqp   : Default = 'no', if set to 'yes' provision's amqp in openstack nodes and
#                 openstack services uses the amqp in openstack nodes instead of config nodes.
#                 amqp_host is neglected if manage_amqp is set
#
env.openstack = {
    'service_token' : '45b925b65ca44a3f90b2f55e67455dc2', # Tenant name of services like nova, neutron, glance...etc.
    'amqp_host' : '10.84.14.45',          # IP of AMQP Server to be used in openstack node
    'manage_amqp' : 'no',                 # Manage seperate AMQP for openstack services in openstack nodes.
    'osapi_compute_workers' : 40,         # Default 40, For low memory system reduce the osapi compute workers thread.
    'conductor_workers' : 40,             # Default 40, For low memory system reduce the conductor workers thread.
}
```

```
#Config node related config knobs
#amqp_hosts : List of customer deployed AMQP servers to be used by config services.
#amqp_port : Port of the customer deployed AMQP servers.
env.cfgm = {
    'amqp_hosts' : ['10.84.14.45'],
    'amqp_port' : '5672'           
}
```

##### Contrail Controller Installation
As testbed is configured, contrail fabric utils can be used to install and provision Contrail Controller.

###### Pre-check
Make sure all nodes are reachable and properly updated in testbed.py. One simple way is to execute and see if it passes. Also see if the command got executed in all nodes

```
fab all_command:"uname –a"
```

###### Multi-Node Setup
In case of a multi Contrail Controller setup node, contrail-install-packages needs to be installed in all nodes except RHOSP nodes. From the first Contrail Controller node, execute below command

```
fab install_pkg_all_without_openstack:/path/to/contrail-install-packages-\<release\>-\<version\>~\<sku\>.el7.noarch.rpm
```


###### Disable iptables:

Contrail install and setup needs Iptables be permanently disabled. This is one of contrail’s known issues and will be addressed in later drops. 

Iptables can be disabled by using below fab tasks. Basically ```fab all_command``` executes the given command in all nodes configured in testbed.py

To Disable IP-Tables in all nodes:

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

###### Install Contrail Controller:
As contrail-install-packages is installed in all Contrail Controller nodes and testbed is configured, All contrail packages required for Contrail Controller installation is available in local repos in each node. Trigger Contrail Controller Installation with below command

```
fab install_without_openstack
```

or

```
fab install_without_openstack:manage_nova_compute=no (To Skip nova compute installation)
```

##### Contrail Controller Provisioning 
Execute below setup to provision Contrail Controller. This step modifies config files for each Contrail components and brings up contrail services

```
fab setup_without_openstack
```

or

```
fab setup_without_openstack:manage_nova_compute=no (To Skip nova compute service configurations)
```
###### Verify Setup
Use commands ```contrail-status``` and ```openstack-status``` commands to verify the setup status.

````
fab all_command:”contrail-status; echo pass”
fab all_command:”openstack-status”

````


###### Important Notes:
1) Currently contrail needs IP tables be disabled. We're working on removing this restriction.

```
iptables --flush
sudo service iptables stop
sudo service ip6tables stop
sudo systemctl stop firewalld
sudo systemctl status firewalld
sudo chkconfig firewalld off
sudo /usr/libexec/iptables/iptables.init stop
sudo /usr/libexec/iptables/ip6tables.init stop
sudo service iptables save
sudo service ip6tables save
```

2) Disable Network Manager:
Network Manager is enabled by default in RHEL. Please disable it by executing below commands in the target nodes.

```
service NetworkManager stop
chkconfig NetworkManager off
```

and in each enabled interface, disable NM_CONTROLLED in config file (available at /etc/sysconfig/network-scripts/) and ensure below configuration is added
```
NM_CONTROLLED=no
ONBOOT=yes
```

3) Services like OVS from RHOSP are not compatible with contrail services. Likewise installing unnecessary packages (eg: some openstack packages have different dependencies than that of contrail) in the contrail nodes may lead to dependency failures. Install only required services/packages in the node.

4) Always check the recommended kernel version to use with contrail nodes before starting the installation.
   To see the current kernel version in the node
   ```
   uname -r
   ```