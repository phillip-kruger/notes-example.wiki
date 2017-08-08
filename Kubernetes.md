(Thanks to [Dean James-Everett](https://github.com/deanjameseverett) for this)

## Introduction
Getting this example running on a [Docker](https://www.docker.com/) container inside [Kubernetes](https://kubernetes.io/), or more specifically, [Minikube](https://github.com/kubernetes/minikube)

## Prerequisites
Install the following on your PC.

* Minikube
* Kubectl

Example on [Arch Linux](https://www.archlinux.org/) using the [AUR](https://aur.archlinux.org/) and [packer](https://github.com/gavinhungry/packer):

`packer -S minikube kubectl-bin`

this will install [minikube AUR](https://aur.archlinux.org/packages/minikube/) and [Kubectl AUR](https://aur.archlinux.org/packages/kubectl-bin/)

## Minikube
You can check that minikube is install:

`minikube version`

Example output:
> minikube version: v0.21.0

Create a minikube on your local PC:

`minikube start --disk-size 50g --memory 4096 --cpus 4`

You can then stop/start your minikube instance

`minikube stop`

`minikube start`

You can see if your local (mini) kubernetes is running:

`kubectl get nodes`

> NAME       STATUS    AGE       VERSION

> minikube   Ready     11h       v1.7.0

----- TODO:
* maven-plugin-k8 -> mvn clean install (Get this from m2 central)
* Dockerfile and other K8 files
* eval $(minikube docker-env)
* mvn mmik8:deploy -Pk8
* kubectl get deployments
* kubectl get pods
* kubectl get services
* kubectl port-forward notes-example-deployment-3952107688-0z0n4 8080:8080
* minikube ssh - into vm k8
* minikube addons enable heapster
* minikube dashboard
