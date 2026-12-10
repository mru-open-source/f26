# Containerization

## What is Containerization?

Containers package up an application along with the libraries and other files it requires to run. Using containers can eliminate the situation where an application runs on one person’s machine, but not another’s, because of differences in the software installed on the two machines. A container image contains all the files needed to run the application, and a container is an instance of that image running.

## Containers vs. Virtual Machines

Containers and virtual machines both provide some degree of isolation, but in different ways. Each virtual machine has its own operating system and kernel, whereas containers use the kernel of the host operating system. Therefore, in general, containers use less of a system’s resources to start and run, than do virtual machines. From a security standpoint, in most cases, virtual machines provide greater isolation.

## Tools to Create Containers

Docker is probably the most popular tool to create and run containers. Instructions to build a container image are written in a `Dockerfile`. Podman doesn’t require a daemon to run, and can run containers as a non-root user. Kubernetes is an open source project to deploy, scale, and manage containerized applications.

## Pros and Cons of Containerization

Using containers to develop and test software ensures a consistent environment. In general, using containers to deploy software is also easier and uses less system resources. There are some drawbacks to using containers. Since containers share the host’s kernel, there are security risks. Container images also need to be updated regularly. As the number of containers increases, so does the complexity of managing them. Containers can only be run on compatible operating systems and hardware.

## Containerization in Open Source and CI/CD

Using containers is of great benefit to open source projects, since contributors use many different computing environments. One example from Lab 7 is the `jpetrucciani/black-check` action on GitHub. This action runs Black to check the formatting of Python code. The action uses a `Dockerfile` and `requirements.txt` file to set up the environment to run Black. Using a specific version of the action increases reproducibility. In this way, some of the variability introduced by differing environments is removed when running tasks in a CI pipeline.

In general, using containers reduces some of the obstacles open source contributors face when creating and testing software on different systems.

## References

- [Lecture 8: Continuous Integration and Deployment](../lectures/08-cicd.md)
- [Lab 7: Continuous Integration Pipelines](../labs/07-ci.md)
- [Docker: What is a Container?](https://www.docker.com/resources/what-container/)
- [Podman](https://podman.io/)
- [Kubernetes Overview](https://kubernetes.io/docs/concepts/overview/)
- [Black-check GitHub Action](https://github.com/jpetrucciani/black-check)
