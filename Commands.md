## Create Commands

| Command | Description | Example |
| --- | --- | --- |
| kubectl create -f deployment.yml  | Creates resources defined in the yml file |
| kubectl create namespace <name_space_name> | creates a namespace |

## Get Commands

| Command | Description | Example |
| --- | --- | --- |
| kubectl get nodes | To view the nodes in the cluster | 
| kubectl get deployments | To list your deployments in the default namespace | -A all namespaces. -n namespace |
| kubectl get services | List running services in the default namespace | -A all namespaces. -n namespace |
| kubectl get secrets | shows all the secret tokens created in the default namespace | -A all namespaces. -n namespace |
| kubectl get namespaces | display all namespaces |
| kubectl get pods | displays all the pods in the default namespace | -A all namespaces. -n namespace |
| kubectl get pods -n \<name-space\> | gets all the pods in the specified namespace |
| kubectl get pods -A | gets all the pods from all the namespaces |

## Describe Commands
| Command | Description | Example |
| --- | --- | --- |
| kubectl describe nodes <node_name> | kubectl get nodes will show you the nodes you can describe |
| kubectl describe secrets <secret_name> | give you the token for the secret |
| kubectl describe namespaces <name_space> | kubectl get namespaces gives you the namespaces to choose |

## Delete Commands

| Command | Description | Example |
| --- | --- | --- |
| kubectl delete services <service_name> | Delete service |
| kubectl delete deployment <deployment_name> | Deletes deployment |

## Scale Commands

| Command | Description | Example |
| --- | --- | --- |
| kubectl scale --replicas=0 deployment/<deployment_name> | Scales pods to 0 |

## Exec Commands
| Command | Description | Example |
| --- | --- | --- |
| kubectl exec -ti <my_pod_name> bash | Open a console on the first container inside the my_pod_name |

## Describe Commands
| Command | Description | Example |
| --- | --- | --- |
| kubectl describe node <insert-node-name-here> | Node status and other details about a node can be displayed using the following command |
| kubectl describe service <service-name> | Get information about the service  |
| kubectl describe pod <pod_name> | describes details about the pod |
| kubectl describe deployment <deployment_name> | describes deployment |

## Log Commands
| Command | Description | Example |
| --- | --- | --- |
| kubectl logs <pod_name> | print the logs from a container in a pod |

## Apply Commands
| Command | Description | Example |
| --- | --- | --- |
| kubectl apply -f <deployment_file> | Updates changes deployment based on changes | Change replicas from 5 to 3 will scale pods from 5 to 3 |




