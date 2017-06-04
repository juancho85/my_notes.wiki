## What it is
* App binaries and dependencies
* Metadata about the image data and how to run it
* Ordered collection of root filesystem changes and execution parameters
* It is not a complete OS! Only the needed dependencies for my app
* Although it can be a complete distribution (as ubuntu, for example)
* A container is just a simple read/write layer on top of an image

## Dockerhub
The apt package system for containers
* [Dockerhub](https://hub.docker.com/)
* [Official Images](https://github.com/docker-library/official-images/tree/master/library)

### List images
`docker image ls`
### Pull an image
`docker pull {image}:{image_tag}`
> Latest tag will be pulled by default

### Image layers
* [Official docs on images and layers](https://docs.docker.com/engine/userguide/storagedriver/imagesandcontainers/#images-and-layers)

### Image history
Returns the individual changes done on an image

`docker image history {image_name}:{image_tag}`

### Image inspect
Returns the JSON metadata about the image

`docker image inspect {image_name}:{image_tag}`

### Image tags
* A pointer/label to a specific image commit (image id).
* There can be multiple tags on a single image id
* New tags can be created on existing images
`docker image tag {source_image}:{source_image_tag} {target_image}:{target_image_tag}`

### Pushing images to docker hub
* Login

`docker login`
* Credentials are stored on the user profile. Check .docker/config.json
* Tag the image with the prefix of the github repo. ex:

`docker image tag alpine:latest juancho85/alpine:default`
* Push
`docker image push juancho85/alpine:default`
> Private repositories can be created. It is done by creating on the website of dockerhub

## Dockerfile
* It is a recipe to create an image
* Each command will go into an image layer

[Example](https://github.com/juancho85/udemy-docker-mastery/tree/master/dockerfile-sample-1)

* **FROM**
  * Specifies the base image
  * Use FROM scratch, to start with an empty container
  * Required value
* **ENV**
  * Environment variables
  * Can be used in the rest of the Dockerfile
  * Runs well on every OS
* **RUN**
  * Shell commands
  * Use "/" to write into different lines
  * Use && to chain run commands (avoid creating multiple layers)
  * Logging: map logs to stdout and stderr (forward to docker log collector)
    * ln -sf /dev/stdout /var/log/nginx/access.log
    * ln -sf /dev/sterr /var/log/nginx/error.log
* **EXPOSE**
  * Expose ports on the docker virtual network
  * You still need to use -p to open/forward these ports on the host
* **CMD**
  * Default command run on container launch
  * Example format: ["nginx", "-g", "daemon off;]
* **WORKDIR**
  * Change working directory
  * Preferred to "Run cd /some/path"

## Build image
`docker image build -t {tag} {build_directory}`
> Use a point in the build_directory to build the image in the current path
> Keep the things that change the most at the end of the docker file. This will ensure that each layer is taken from the cache, because after a change in a layer is detected, all the layers after that have to be built again

## Inheritance
When defining a FROM image in a docker file we inherit everything (except ENV's)