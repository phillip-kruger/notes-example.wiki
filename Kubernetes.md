(Thanks to [Dean James-Everett](https://github.com/deanjameseverett) for helping on this)

## Introduction
Getting this example running on a [Docker](https://www.docker.com/) container inside [Kubernetes](https://kubernetes.io/), or more specifically, [Minikube](https://github.com/kubernetes/minikube)

## Prerequisites
Install the following on your PC.

* Minikube
* Kubectl

Example on [Arch Linux](https://www.archlinux.org/) using the [AUR](https://aur.archlinux.org/) and [packer](https://github.com/gavinhungry/packer):

`packer -Ss minikube`
`packer -Ss kubectl-bin`


 clone
https://github.com/deanjameseverett/k8-ces

setup.sh

minikube stop/start
minikube start --kubernetes-version v1.7.0

kubectl get nodes


maven-plugin-k8 -> mvn clean install


eval $(minikube docker-env)

mvn mmik8:deploy -Pk8

kubectl get deployments
kubectl get pods

kubectl get services

kubectl port-forward notes-example-deployment-3952107688-0z0n4 8080:8080

minikube ssh - into vm k8

minikube dashboard