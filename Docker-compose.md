* Configure relationships between containers
* Save run settings
* Create one-liner dev environnments startups

### YAML-formatted file describes:
* Containers
* Networks
* Volumes

### CLI tool dcoker-compose
* Used for local dev/test automation (not suited for prod)
* Comes bundled for Windows/Mac, but separate for Linux
* `docker-compose --help` available commands
* `docker-compose up` setup volumes networks and start all containers
* `docker-compose down` stop all containers and remove cont/vol/net

### docker-compose.yml
* Versions: 1, 2, 2.1, 3, 3.1
* YAML file can be used with docker-compose for local docker automation or...
* With docker directly in production with Swarm (as of v1.13)
* `docker-compose --help`
* docker-compose.yml is the default filename. Custom name can be used with `docker-compose -f`

### Using compose to build
* Will build images with `docker-compose up` if not found in cache
* Also rebuild with `docker-compose build`
* Note how we specify a Dockerfile. If and image is specified, the image created will have that name

```yaml
services:
  proxy:
    build:
      context: .
      dockerfile: nginx.Dockerfile
```