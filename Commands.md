## Create Commands

| Command | Description | Example |
| --- | --- | --- |
| kubectl create -f deployment.yml  | Creates resources defined in the yml file |

## Get Commands

| Command | Description | Example |
| --- | --- | --- |
| kubectl get nodes | To view the nodes in the cluster |
| kubectl get deployments | To list your deployments |
| kubectl get services | List running services |

## Delete Commands

| Command | Description | Example |
| --- | --- | --- |
| kubectl delete services <service_name> | Delete service |
| kubectl delete deployment <deployment_name> | Deletes deployment |

## Scale Commands

| Command | Description | Example |
| --- | --- | --- |
| kubectl scale --replicas=0 deployment/<deployment_name> | Scales pods to 0 |

## Scale Commands

| Command | Description | Example |
| --- | --- | --- |
| kubectl exec -ti <my_pod_name> bash | Open a console on the first container inside the my_pod_name |



