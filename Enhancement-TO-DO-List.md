# TO DO

## High Priority
- [X] Secure Redis with AUTH

## Session Key Server
- [X] Java Clients for KRB, LDAP, custom Login Module using JAAS (https://github.com/s-u/SessionKeyServer/blob/master/README.md)

## Amazon Friendly RCloud

- [x] Find the API for obtaining EC2 public address and other metadata (Detect from build script if its a AWS env)
- [ ] Create a management page for configuring rcloud.conf when not present with EC2 Public Key Auth
- [ ] Allow RCloud to start without rcloud.conf and redirect to the configuration management page
- [ ] Add build script in boot script sequence of EC2
- [ ] Finalize with a Public AMI in the AMI repository

## Docker Friendly RCloud

- [ ] Dockerize RCloud Build Scripts
- [ ] Ubuntu/Debian OS Base 
 -- [ ] Create one for SKS ? 
- [ ] Push the container to Docker HUB for public available containers [https://registry.hub.docker.com/]
- [ ] Merge with the rocker project ?

## Ubuntu Repository

- [ ] Create a privately managed Labs PPA or AT&T Research PPA
- [ ] Build aptitude friendly project for configure and make of RCloud as an application
- [ ] Find out what it takes to publish in Ubuntu Universe Rep.

## Mac OS X Friendly RCloud - for use when there is no connectivity

- [ ] Create a package installer 
- [ ] Help user set up some variables such as CRAN repo, Python repo
- [ ] Help user install (pre-fetch) packages such as Math-Jax
- [ ] Help user connect to local Github on Mac 

## Logs
- [ ] Introduce more logging metrics for runtime profiling