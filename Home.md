## References
1. [Video on this code](https://www.youtube.com/watch?v=1xo-0gCVhTU)
2. [Dockerize Node Express](https://nodejs.org/en/docs/guides/nodejs-docker-webapp/)
3. [How to delete Kubernetes deployment](https://www.youtube.com/watch?v=2yMf_fkHQYw)
4. [Kubernetes Concepts](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
5. [Kubernetes on Docker Desktop](https://www.youtube.com/watch?v=jWupQjdjLN0&t=151s)
6. [Installing Node Express](https://expressjs.com/en/starter/installing.html)
7. [Kubernetes in 5 minutes](https://www.youtube.com/watch?v=PH-2FfFD2PU)
8. [Kubernetes Dashboard](https://www.youtube.com/watch?v=aB0TagEzTAw)

## Deploy a docker image of node express to a kubernetes cluster

1. Create hello world node express app
   * Create package.json<br/>
     `npm init`
   * install node express<br/>
     `npm i express --save`
   * create index.js file that runs hello world
   * start the app and test<br/>
     `npm start`<br/>
     `localhost:8080`
   * Stop the app<br/>
      `Ctl-c`
   
2. Create a docker image of node express app
   * Create Dockerfile that copies node express into the docker image
   * Create a .dockerignore file and put node_modules in it so it doesn't copy it into the image since npm install will create it
   * Create Docker Image<br/>
     `docker build . -t nuttyoctopus/exampleapp`
   * Create Docker Container and Test<br/>
     `docker run -p 8080:8080 nuttyoctopus/exampleapp`
   * Stop the container
     `docker kill nuttyoctopus/exampleapp`

3. <a name="deploykubernetes"></a> Deploy docker image to kubernetes 
   * Create deployment.yml file
   * Create kubernetes service, master, and nodes based of yml file <br />
     `kubectl create -f deployment.yml`
   * Check the number of pods running<br />
     `kubectl get pods`
   * Check the service is running<br/>
     `kubectl get service`
   * Check the deployment is running<br/>
     `kubectl get rs`
   * Test Kubernetes cluster <br />
     `localhost:8081`
   * Scale down to zero to turn of Kubernetes cluster <br/>
     `kubectl scale --replicas=0 deployment/myappdeployment`
   * Remove the Kubernetes cluster
     * Remove the service <br />
       `kubectl get services`<br/>
       `kubectl delete services <service_name>`
     * Remove deployment<br />
       `kubectl get deployment` <br />
       `kubectl delete deployment <deployment_name>`