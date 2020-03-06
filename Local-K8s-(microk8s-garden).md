# Requirements
* `docker`
* `kubectl` [install instructions](https://kubernetes.io/docs/tasks/tools/install-kubectl/)
* `kubectx` (recommended) [install instructions](https://github.com/ahmetb/kubectx#installation)
* `ufw` (recommended)

# Initial Setup
* Install `microk8s` as described on <https://microk8s.io/docs/>
* Run `microk8s.inspect` and fix any issues with the provided commands
* install `garden` with `curl -sL https://get.garden.io/install.sh | bash`
* Run through the steps described on <https://docs.garden.io/guides/local-kubernetes>
* Initialize a garden environment using `garden plugins local-kubernetes cluster-init`
  * **important:** you need to be in the root project `kwiz/`
* Ensure that all base services are running using `microk8s.kubectl get --all-namespaces pods`

# K8s Dashboard
* Enable the k8s `dashboard` using `microk8s.enable dashboard`
* Get the access token using
  * `token=$(microk8s.kubectl -n kube-system get secret | grep default-token | cut -d " " -f1)`
  * `microk8s.kubectl -n kube-system describe secret $token`
* Setup proxy access to the cluster using `microk8s.kubectl proxy`
* Open <http://localhost:8001/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy>
* Login using the previously extracted token

# Working with Garden
* Run the application in development mode using `garden dev`
