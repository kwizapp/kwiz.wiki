# Working with Garden
**TL;DR:** If you installed everything that is written below and everything works, you can run an application in development mode like so:

```bash
cd to/kwiz/service
garden dev
```

# Requirements
* `docker`
* `kubectl` [install instructions](https://kubernetes.io/docs/tasks/tools/install-kubectl/)
* `kubectx` (recommended) [install instructions](https://github.com/ahmetb/kubectx#installation)
* `ufw` (recommended)

# Initial Setup

## microk8s
First, install `microk8s` as described on <https://microk8s.io/docs/>

Then run the command `microk8s.inspect`. If you get issues, fix them by following the instructions.

## garden

Install `garden` with `curl -sL https://get.garden.io/install.sh | bash`

Then, run go the steps described on <https://docs.garden.io/guides/local-kubernetes>. This will tell you to create a config file.

**Initialize a garden environment:**
```bash
cd path/to/kwiz
garden plugins local-kubernetes cluster-init
```

**Issues after running the previous command:**
- make sure to add your user to the microk8s group
- try recreating the config file like so:
    ```bash
    rm -rf $HOME/.kube
    mkdir $HOME/.kube
    microk8s.kubectl config view --raw > $HOME/.kube/microk8s.config
    garden plugins local-kubernetes cluster-init
    ```
* Ensure that all base services are running using `microk8s.kubectl get --all-namespaces pods`

## K8s Dashboard
**Enable dashboard**
```bash
microk8s.enable dashboard
```
**Create access token**
```bash
token=$(microk8s.kubectl -n kube-system get secret | grep default-token | cut -d " " -f1)
microk8s.kubectl -n kube-system describe secret $token
```
**Setup proxy access to the cluster**
```bash
microk8s.kubectl proxy
```
**Login to dashboard**
1. Open <http://localhost:8001/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy>
2. Login using the previously extracted token
