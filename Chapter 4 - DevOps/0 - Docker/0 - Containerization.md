# Containerization

## Overview

To familiarize yourself with the practical application of Docker, visit <https://www.docker.com/101-tutorial/> and go through the tutorial. It will help you get started and prepare yourself for the next exercise where you will have to run things from scratch.

Containers are the next step after the Virtual Machines you met in Chapter 0.

## Goals

- Understand what came before containers and what problem they solve.
- Understand what a container is to the Linux kernel.
- Understand images: how a Dockerfile becomes one, how layers work, and where images are stored.
- Understand how a container starts, receives signals, and stops.
- Know how to debug a container, and how to run one with as few privileges as possible.
- Understand Docker networking and what Docker Compose adds.

## Outcome

Questions that you should know the answer to at the end of the study block:

1. What came before containerization? Compare "Bare Metal" deployments to Virtual Machines. What problem does running many different apps across many different environments (dev, QA, prod) create, and how did it lead to the need for containers?
2. Is a container closer to a virtual machine or to a regular process? What does the Linux kernel provide that makes containers possible?
3. What is an image, and what is a Dockerfile? What happens behind the scenes between running `docker build` and having an image?
4. Which Dockerfile instructions add a new layer to the image? Why is it a common practice to combine commands (like `apt-get update && apt-get install`) into a single `RUN` instruction?
5. How does Docker use a "Copy-on-Write" (CoW) strategy? If you delete a file in a top layer that existed in a bottom layer, does the image actually get smaller?
6. Where are images stored, locally and remotely? What is a registry?
7. What states can a container be in, and what moves it from one state to another?
8. How do the `ENTRYPOINT` and `CMD` instructions differ? Both seem to start the application, but how do they behave when you pass arguments to the container?
9. What is the difference between Linux PID 1 and a container's PID 1? How does that affect the way your app handles the signals sent by `docker stop`?
10. An app in a running container is misbehaving. How do you investigate? What can you still check if the container has already exited?
11. What is the "Principle of Least Privilege"? What are the risks of running your application inside a container as the root user?
12. What is a bridge network? How does a container on one communicate with the outside internet, and how does it communicate with another container on the same host?
13. What does Docker Compose give you over running each container by hand? How do you make sure an app starts only once its database is ready for connections?

### Links

Here you will find useful links that can help you base yourself onto the subjects:

**Containerization**

- <https://learn.microsoft.com/en-us/virtualization/windowscontainers/about/containers-vs-vm>

**Image**

- <https://kubernetes.io/docs/concepts/containers/images/>
- <https://docs.docker.com/learn/paths/build-and-share-your-own-images/>
- <https://docs.docker.com/engine/storage/drivers/>
- <https://aws.amazon.com/compare/the-difference-between-docker-images-and-containers/>

**Container**

- <https://www.docker.com/resources/what-container/>
- <https://www.redhat.com/en/topics/containers>
- <https://kubernetes.io/docs/concepts/containers/>

**Docker**

- <https://www.baeldung.com/ops/docker-guide>
- <https://www.geeksforgeeks.org/devops/introduction-to-docker/>
- <https://docs.docker.com/learn/>
- <https://www.geeksforgeeks.org/devops/what-is-dockerfile-syntax/>
- <https://docs.docker.com/build/building/best-practices/>
- <https://www.digitalocean.com/community/tutorials/how-to-debug-and-fix-common-docker-issues>
- <https://docs.docker.com/learn/content/run-a-multi-container-app-with-compose/>

**Docker commands**

- <https://www.docker.com/resources/cli-cheat-sheet/>
- <https://www.geeksforgeeks.org/devops/docker-instruction-commands/>
- <https://www.bmc.com/resources/topics/docker-commands.html>

**Videos**

- <https://www.youtube.com/watch?v=DQdB7wFEygo>
- <https://www.youtube.com/watch?v=3c-iBn73dDE>
- <https://www.youtube.com/watch?v=gAkwW2tuIqE>
