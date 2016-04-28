Tredly-Host has the concept of Partitions, ContainerGroups and Containers. Whenever a container is created, it is created inside a partition. Tredly-Host is installed with a default partition.

Tredly-Host has the concept of:

1. Partitions
2. Containers
3. ContainerGroups

Partitions can be considered like Virtual Machines, with ContainerGroups and Containers inside them. Partitions have the following features:

1. Their own storage area where files and folders can be stored for use by Containers created within the partition. 
2. CPU, RAM, HDD resource limits
3. ipv4Whitelist to allow you to restrict incoming access to the containers created on a partition to a particular IP or subnet.

Tredly-Host is configured with the "default" partition, which has no CPU, RAM or HDD limits.
Partitions are particularly useful for things like environments (production, staging, integration etc).

Containers are created inside a Partition. Like Partitions, Containers can also be thought of as virtual machines. Containers are configured through the use of the Tredlyfile. Containers can only communicate with other containers within their containerGroup and the outside world.

ContainerGroups allow you to group Containers together so that the containers can directly communicate. This functionality is particularly useful for creating multiple containers that service a single URL or port. One container accepts the traffic from the URL or port but offloads all processing to a collection of different containers. An example might be a high traffic wordpress blog: You create 1 nginx container that can deal with 100,000 connections a second, a mysql container that stores the data and a php-fpm container that does the php processing (with replicate=yes).

Tredly-Host also has an internal Layer 7 Proxy (HTTP/HTTPS Proxy). For the Proxy to be able to do SSL connections, it needs to have SSL certificates installed in it. You will need to copy your SSL certificates to Tredly-Host (rsync is the best way) and then copy them into `/usr/local/etc/nginx/ssl/`

You will also need to get your container files onto Tredly-Host. Currently Tredly-Host does not have an API to allow you to push container files to it - though this functionality is being perfected as I write this. Rsync is the recommended option to get your container files to Tredly-Host at this point.