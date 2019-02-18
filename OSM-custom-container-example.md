# 2019-02-12 vim-emu custom container example

## Basics
```sh
# Start emulator with exposed OpenStack ports (this is not done by default installation)
docker run --name vim-emu -t -d --rm --privileged -p 6001:6001 -p 9005:9005 -p 10243:10243 -p 9775:9775 -p 10697:10697 --pid='host' --network=netosm -v /var/run/docker.sock:/var/run/docker.sock vim-emu-img python examples/osm_default_daemon_topology_2_pop.py

# configure OpenStack client
export OS_USERNAME=username
export OS_PASSWORD=password
export OS_TENANT_NAME=tenantName
export OS_TENANT_ID=fc394f2ab2df4114bde39905f800dc57
export OS_AUTH_URL=http://127.0.0.1:6001/v2.0
export OS_IDENTITY_API_VERSION=2
export OS_REGION_NAME=RegionOne

# test
openstack image list
openstack server list
```

## Build a custom container
### Dockerfile

Not every Docker image directly works, since they might miss tools like `ifconfig` etc. which are required by the emulator as described [here](https://github.com/containernet/containernet/wiki/Container-Requirements-and-Compatibility) and [here](https://github.com/sonata-nfv/son-emu/wiki/Container-Requirements). So we use a default Ubuntu image as basis and start from there:

```dockerfile
FROM ubuntu:trusty
RUN apt-get update
RUN apt-get install -y apache2
ENV VIM_EMU_CMD "apachectl -D FOREGROUND"
CMD /bin/bash
```

Build `docker build -t testcontainer .`


### Modify VNFD from existing ping_pong example to use custom Container

Modify example VNFD to point to custom container: `vim vim-emu/examples/vnfs/pong_vnf/pong_vnfd.yaml`

```yaml
# ...
image: "testcontainer"
# ...
```

Pack `tar -zcvf pong.tar.gz pong_vnf`

### Deployment with OSMr5

* Follow the walkthrough from the wiki: [VIM emulator - OSM Public Wiki](https://osm.etsi.org/wikipub/index.php/VIM_emulator).
* The “pong” VNF will now use your custom container

Check the deployment
```sh
osm ns-list
openstack server list
```

Check if the custom container works
```sh
# log into ping VNF
docker exec -it mn.dc1_test-1-ubuntu-1 /bin/bash
# ping the pong VNF
ping 192.168.100.4
# install curl to check if apache in custom container works
apt-get update && apt-get install -y curl
# access the http server of the cutsom container
curl http://192.168.100.4
```



## Notes
* do not put `latest` to image name in VNFD
* httpd container does not seem to work directly because tools like ipconfig are missing
* better: build custom container based on ubuntu image
	* https://github.com/containernet/containernet/wiki/Container-Requirements-and-Compatibility
	* https://github.com/sonata-nfv/son-emu/wiki/Container-Requirements
- [x] access docker container with vim-emu from host machine? expose ports or so?