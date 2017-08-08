(Thanks to [Dean James-Everett](https://github.com/deanjameseverett) for helping on this)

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