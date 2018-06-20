###  1. Prerequisite
This guide is tested against CentOS 7.4 therefore, it expects CentOS 7.4 as base host.

### 2. Setup base host
Update host OS first.<br>
```
# sudo su
# yum update
```
Since, this deployment is container based therefore, Docker is used to deploy and maintain containers.<br>
```
# yum install docker
```
### 3. Clone dev setup repo

```
# git clone https://github.com/Juniper/contrail-dev-env
# cd contrail-dev-env
```
### 4. Execute script to start containers

Execute the script under contrail-dev-env directory to start containers.<br>
```
# ./startup.sh
```
Execution of the above script starts three containers. You may check these containers using following command.<br>
```
# docker ps -a
```
Following three containers should be up and running.<br>
```
contrail-developer-sandbox
contrail-dev-env-rpm-repo
contrail-dev-env-registry
```

**Possible Issues:**\
You may face undergiven problems up till now.<br>
**Issue #1:** If above scripts fails to execute or you don't see any container running verify that docker service is running.<br>
```
# systemctl status docker.service
```
If you see docker engine disabled or not in a running state then execute undergiven commands.<br>
```
# systemctl enable docker.service
# systemctl start docker.service
```
If you are unable to start docker after execution of above commands then remove **docker** directory under /var/lib.<br>
```
# rm -rf /var/lib/docker
```
**Issue #2:** sed: can't read /etc/sysconfig/docker-storage: No such file or directory <br>
To solve the mentioned problem execute the following command under root user.
```
# cat "DOCKER_STORAGE_OPTIONS=--storage-opt dm.basesize=20G \"--storage-driver devicemapper --storage-opt dm.fs=xfs --storage-opt dm.thinpooldev=/dev/mapper/docker-thinpool --storage-opt dm.use_deferred_removal=true --storage-opt dm.use_deferred_deletion=true \"" >> /etc/sysconfig/docker-storage
```
### 5. Connect to contrail-developer-sandbox

Execute following command to connect to a container titled **contrail-developer-sandbox**.<br>
```
# docker attach contrail-developer-sandbox
```
### 6. Run scons, UT, make RPMS or make containers

Execute following commands to the attached container.<br>
```
# cd /root/contrail-dev-env
# make sync
# make fetch_packages
# make setup
# make dep
```
**Optional:** if you want to work on other version of code, e.g. R5.0, start with following steps before the "Required" part:<br>

```
# cd /root/contrail
# git config --global user.name "Your Name"
# git config --global user.email "your@e-mail.com"
# repo init -b R5.0
```

Now you can run any commands using the source code sandbox e.g.<br>
```
# cd /root/contrail
# scons
```

**Possible Issues:**\
You may face considered problems up till now.<br>
**Issue #1:** make: *** /lib/modules/3.10.0-862.3.2.el7.x86_64/build: No such file or directory.  Stop.<br>
To solve this issue you just need to update the attached container and install a package kernel-devel.<br>
```
# yum update
# yum install kernel-devel
```
Now you are good to go.

### 7. Testing and Deployment
This phase of deployment is tested on a different machine with same host OS i-e CentOS 7.4.
#### Setup base host
 1. **Install Ansible**
```
yum -y install epel-release 
yum -y install git ansible-2.4.2.0
```
2. **Clone contrail-ansible-deployer**
```
cd
git clone http://github.com/Juniper/contrail-ansible-deployer
cd contrail-ansible-deployer
```
3. **Configure necessary parameters config/instances.yaml under appropriate parameters**
Here's the bare minimal configuration for single node, single interface all-in-one cluster.
```
provider_config:
  bms:
    ssh_passwd: <Pwd> # if no public private keys are being used
    ssh_user: root
    ntpserver: 210.173.160.27
    domainsuffix: localdomain
    ssh_public_key: /path/to/id_rsa.pub # if no ssh password is being used
    ssh_private_key: /path/to/id_rsa # if no ssh password is being used 

instances:
  bms1:
    provider: bms
    ip: <IP of Instance where deployment needs to be done>
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
      vrouter:
      openstack:
      openstack_compute:
global_configuration:
  CONTAINER_REGISTRY: <ip>:<port> # need ip and port of contrail registry if you build contrail yourself otherwise, it fetches contrail containers for docker hub 
contrail_configuration:
  CONTRAIL_VERSION: ocata-5.0-20180219195722
  RABBITMQ_NODE_PORT: 5673
  AUTH_MODE: keystone
  KEYSTONE_AUTH_URL_VERSION: /v3
kolla_config:
  kolla_globals:
    enable_haproxy: no
  kolla_passwords:
    keystone_admin_password: <Keystone Pwd>
```

If you are unfamiliar with RSA key value pair use th given link to follow along.<br>
[Set up SSH public-key authentication to connect to a remote system](https://kb.iu.edu/d/aews)<br>
4. **Install Contrail and Kolla requirements**<br>
The following playbook installs packages on the deployer host as well as the target host required to bring up the kolla and contrail containers<br>
```
ansible-playbook -i inventory/ -e orchestrator=openstack playbooks/configure_instances.yml
```
**Possible Issues**<br>
You may face undergiven problems up till now.<br>
**Issue #1:** Docker Versions Conflicts<br>
This problem arises when you have pre-installed docker on you host. To resolve this issue uninstall previous version of docker and leave its installation to ansible. If you do not want to leave it on ansible than use the following command to install the specific version of docker, so that no conflict arises.
```
yum install -y --setopt=obsoletes=0 \
  docker-ce-17.03.1.ce-1.el7.centos \
  docker-ce-selinux-17.03.1.ce-1.el7.centos
```
You can change the version of docker in the above command.

### 8. Deploy contrail and kolla containers
Use the undergiven commands to deploy contrail and kolla containers.
```
ansible-playbook -i inventory/ playbooks/install_openstack.yml
ansible-playbook -i inventory/ -e orchestrator=openstack playbooks/install_contrail.yml
```
**Possible Issues**<br>
You may face undergiven problems up till now.<br>
**Issue #1:** APIError: 500 Server Error: Internal Server Error (\"{\"message\":\"Get https://\<IP\>:\<Port\>/v1/_ping: dial tcp \<IP\>:\<Port\>: getsockopt: connection refused\"}<br>
