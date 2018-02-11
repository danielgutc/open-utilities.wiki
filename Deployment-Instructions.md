# DC/OS Test Environment
This section provides instructions to deploy Open Utilities in a DC/OS cluster. Commands are executed using root user.

## Host Configuration
TODO Install Virtualbox
TODO Configure NFS service
## Private Docker Registry
TODO
## DC/OS cluster
### Create the Cluster
Follow the instructions at https://github.com/dcos/dcos-vagrant to install a DC/OS cluster using Vagrant. Example installation uses 1 master, 3 private and 1 public worker nodes.

```
m1:
  ip: 192.168.65.90
  cpus: 2
  memory: 2048
  type: master
a1:
  ip: 192.168.65.111
  cpus: 4
  memory: 6144
  memory-reserved: 512
  type: agent-private
a2:
  ip: 192.168.65.121
  cpus: 4
  memory: 6144
  memory-reserved: 512
  type: agent-private
a3:
  ip: 192.168.65.131
  cpus: 4
  memory: 6144
  memory-reserved: 512
  type: agent-private
p1:
  ip: 192.168.65.60
  cpus: 2
  memory: 1536
  memory-reserved: 512
  type: agent-public
  aliases:
  - spring.acme.org
  - oinker.acme.org
boot:
  ip: 192.168.65.50
  cpus: 2
  memory: 1024
  type: boot
```
### Nodes Configuration
Each node must be configured with a NFS remote storage used to persist external volumes required by services such PostgreSQL. Java is also required.
```
yum -y install java nfs-utils
```
Once NFS client is installed, a NFS mount is configured to access the remote folder in the host server.
```
echo '192.168.65.1:/opt/DataCenter/nfs /mnt/nfs nfs rsize=8192,wsize=8192,timeo=14,intr' >> /etc/fstab
```
And mount folder created.
```
mkdir -p /mnt/nfs
mount /mnt/nfs
```

It is required to install the self signed certificates in order to use the private registry. For that purpose, a new folder with the name of the private repository is created and copy the certificate files. During the installation process the files can be available in the shared NFS remote folder and later removed for security reasons.
```
mkdir -p /etc/docker/certs.d/vhs-registry:5000
cp /mnt/nfs/certs/vhs-registry.crt /etc/docker/certs.d/vhs-registry:5000/ca.crt
```
Also, the CA file must be installed at OS level and Docker must be restarted.
```
update-ca-trust force-enable
cp /mnt/nfs/certs/CA.crt /etc/pki/ca-trust/source/anchors/
update-ca-trust extract
systemctl restart docker
```
Finally, add the private repository IP to the hosts file
```
echo  '192.168.xxx.xxx vhs-registry' >> /etc/hosts
```
These instructions must be executed in the master and all worker nodes.

# Single VM for Development
# Continuous Integration
# Development Environment
 
