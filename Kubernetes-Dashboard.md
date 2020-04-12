## References
* [Setting Up Kubernetes Dashboard](https://www.youtube.com/watch?v=aB0TagEzTAw)
* [Setting Up Kubernetes Dashboard ](https://www.youtube.com/watch?v=RNgjy31gFuI)
* [Kubernetes Dashboard Github](https://github.com/kubernetes/dashboard)

## How to setup Kubernetes Dashboard

0. This command starts a proxy to the Kubernetes API server
* `kubectl proxy'

1. Get Kubernetes Dashboard
* `kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0-rc7/aio/deploy/recommended.yaml`

2. Navigate to the kubernetes dashboard
* `http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/`
*  You will get prompted to login.  If you don't have a token the steps below will create one

3. Create a dashboard service account
* `kubectl create serviceaccount dashboard -n default`

4. Creae a cluster role binding
* `kubectl create clusterrolebinding dashboard-admin -n default --clusterrole=admin`

5. Create a secret key
* `kubectl get secret $(kubectl get serviceaccount dashboard -o jsonpath="{.secrets[0].name}") -o jsonpath="{.data.token}" | base64 --decode`
* Save the token in a safe place
* Copy the key and put in the browser dialog for token choice that occured in step 2