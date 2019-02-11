# Single VM for Development
TODO
# Continuous Integration
The Continuous Integration server holds all the services required for building, registering and deploying the artifacts required for the platform. It is composed by a well known set of DevOps tools:
* Jenkins, for continuous integration and delivery
* Docker private registry, to store docker images
* Docker registry web interface, to manage the private images.
* Httpd, to Spark jobs delivery.

CI server is based on Centos and docker. Follow the instructions located at https://docs.docker.com/install/linux/docker-ee/centos/ to install Docker CE in a Centos VM and set the hostname as vhs-registry. Make sure the DHCP service assigns a static IP for the server. In this guide, the IP assigned is 192.168.0.17.

Docker must be run exposing a tcp interface. First step is to disable Docker service.
```
$ systemctl disable docker
$ systemctl stop docker
```

Docker must be executed manually each time the VM is started.
```
$ dockerd -H unix:///var/run/docker.sock -H tcp://192.168.0.17 &
```
TODO configure docker service to expose the interface.

Configure the NFS client and the host network mount.
```
$ yum -y install nfs-utils
$ echo '192.168.65.1:/opt/DataCenter/nfs /mnt/nfs nfs rsize=8192,wsize=8192,timeo=14,intr' >> /etc/fstab
$ mkdir -p /mnt/nfs
$ mount /mnt/nfs
```
Create a self signed certificate that will be used by Docker private registry.
```
TODO
```
Copy the certificate in a shared location where later can be imported in each docker machine. This location is TEMPORAL as certificates must be kept in a secured place.
```
$ $ mkdir -p /mnt/nfs/certs
$ cp vhs-registry* /mnt/nfs/certs
```
Install portainer for convenience.
```
$ docker volume create portainer_data
$ docker run -d -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer
```
Install docker private registry. Next command must be created in /mnt/nfs, so the certificates can be loaded. Images will be stored in /mnt/nfs/registry
```
$ docker run -d -p 5000:5000 --name registry -v `pwd`/certs:/certs -v /mnt/nfs/registry/:/var/lib/registry -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/vhs-registry.crt -e REGISTRY_HTTP_TLS_KEY=/certs/vhs-registry.key registry:2
```
Install registry web tool.
```
docker run -d -p 5001:8080 --add-host vhs-registry:192.168.0.17 --name registry-web -e REGISTRY_URL=https://vhs-registry:5000/v2 -e REGISTRY_NAME=vhs-registry -e REGISTRY_TRUST_ANY_SSL=true hyper/docker-registry-web
```
Install Jenkins using portainer ensuring that:
* /var/docker_home is mapped to a persistent storage
* Set the env variable DOCKER_HOST=tcp://vhs-registry:2375 (required by docker-spotify maven docker plugin)
* Add vhs-registry as new hostname
```
TODO Provide the command line to run Jenkins as required.
```
TODO Instructions to configure Jenkins jobs. 

Finally, install httpd service. It will be used to provide the artifacts to Spark jobs.
```
TODO Provide the command line to run httpd as required.
```

# Development Environment
TODO

# DC/OS Test Environment
This section provides instructions to deploy Open Utilities in a DC/OS cluster. Commands are executed using root user.

## Host Configuration
TODO Install Virtualbox
TODO Configure NFS service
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
$ yum -y install java nfs-utils
```
Once NFS client is installed, a NFS mount is configured to access the remote folder in the host server.
```
$ echo '192.168.65.1:/opt/DataCenter/nfs /mnt/nfs nfs rsize=8192,wsize=8192,timeo=14,intr' >> /etc/fstab
```
And mount folder created.
```
$ mkdir -p /mnt/nfs
$ mount /mnt/nfs
```

It is required to install the self signed certificates in order to use the private registry. For that purpose, a new folder with the name of the private repository is created and copy the certificate files. During the installation process the files can be available in the shared NFS remote folder and later removed for security reasons.
```
$ mkdir -p /etc/docker/certs.d/vhs-registry:5000
$ cp /mnt/nfs/certs/vhs-registry.crt /etc/docker/certs.d/vhs-registry:5000/ca.crt
```
Also, the CA file must be installed at OS level and Docker must be restarted.
```
$ update-ca-trust force-enable
$ cp /mnt/nfs/certs/CA.crt /etc/pki/ca-trust/source/anchors/
$ update-ca-trust extract
$ systemctl restart docker
```
Finally, add the private repository IP to the hosts file
```
$ echo  '192.168.0.17 vhs-registry' >> /etc/hosts
```
These instructions must be executed in the master and all worker nodes.

 
