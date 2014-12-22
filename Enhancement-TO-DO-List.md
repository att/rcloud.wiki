# TO DO

## High Priority
- [X] Secure Redis with AUTH ???

## Session Key Server
- [ ] Java Clients for KRB, Radius, PAM using JAAS maybe ???

## Amazon Friendly RCloud

- [x] Find the API for obtaining EC2 public address and other metadata (Detect from build script if its a AWS env)
- [ ] Create a management page for configuring rcloud.conf when not present with EC2 Public Key Auth
- [ ] Allow RCloud to start without rcloud.conf and redirect to the configuration management page
- [ ] Add build script in boot script sequence of EC2
- [ ] Finalize with a Public AMI in the AMI repository

## Docker Friendly RCloud

- [ ] Dockerize RCloud Build Scripts (Possibly leverage cloud foundry scripts]
- [ ] Ubuntu and RedHat OS Bases:
 -- [https://registry.hub.docker.com/_/centos/]
 -- [https://registry.hub.docker.com/_/ubuntu/]
 -- [https://registry.hub.docker.com/_/redis/]
 -- [https://registry.hub.docker.com/u/yoshz/solr/]
 -- [ ] Create one for SKS ? 
- [ ] Push the container to Docker HUB for public available containers [https://registry.hub.docker.com/]

## Ubuntu Repository

- [ ] Create a privately managed Labs PPA or AT&T Research PPA
- [ ] Build aptitude friendly project for configure and make of RCloud as an application
- [ ] Find out what it takes to publish in Ubuntu Universe Rep.

## Logs
- [ ] Introduce more logging metrics for runtime profiling