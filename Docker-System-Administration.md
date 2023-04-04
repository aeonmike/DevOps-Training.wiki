# Docker System Administration


# Docker Architecture and Theory	

Docker is a containerization technology that allows applications to be packaged and run in an isolated environment. At a high level, Docker consists of three main components:

* Docker Engine - the core component that runs containers and manages images.
* Docker Hub - a cloud-based service that allows users to store and share Docker images.
* Docker CLI - a command-line interface that allows users to interact with Docker.

Docker uses a client-server architecture, where the Docker client communicates with the Docker daemon (server) to perform container and image operations. The Docker daemon runs on the host machine and manages containers, images, networks, and storage.

Containers are lightweight, standalone, and executable packages that contain everything needed to run an application, including code, libraries, dependencies, and runtime environment. Containers are isolated from each other and the host system, which provides security and ensures that the application runs consistently across different environments.

Images are templates for containers that specify the application code and runtime environment. Images are created from a Dockerfile, which is a text file that contains instructions for building the image. Images are stored in registries, such as Docker Hub, and can be shared and reused by others.

Docker also provides a networking system that allows containers to communicate with each other and the host system. Containers can be connected to multiple networks and exposed to the outside world through ports.

**Overall, Docker provides a powerful and flexible way to package, deploy, and run applications in a portable and consistent manner.**