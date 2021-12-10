Welcome to the kubernetes-examples wiki!

## Argo Quick Start Installation

### Installation
kubectl apply -n argo -f https://raw.githubusercontent.com/argoproj/argo/stable/manifests/quick-start-postgres.yaml

### Smoke Test Examples
argo submit -n argo --watch https://raw.githubusercontent.com/argoproj/argo/master/examples/hello-world.yaml

