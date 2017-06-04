* Configure relationships between containers
* Save run settings
* Create one-liner dev environnments startups

### YAML-formatted file describes:
* Containers
* Networks
* Volumes

### CLI tool dcoker-compose
Used for local dev/test automation

### docker-compose.yml
* Versions: 1, 2, 2.1, 3, 3.1
* YAML file can be used with docker-compose for local docker automation or...
* With docker directly in production with Swarm (as of v1.13)
* `docker-compose --help`
* docker-compose.yml is the default filename. Custom name can be used with `docker-compose -f`