Welcome to the kubernetes wiki!

# References
1. [Video on this code](https://www.youtube.com/watch?v=1xo-0gCVhTU)
2. [Dockerize Node Express](https://nodejs.org/en/docs/guides/nodejs-docker-webapp/)

# Steps

1. Create hello world node express app
   * Create package.json<br/>
     `npm i`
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
   * Create Docker Image<br/>
     `docker build . -t nuttyoctopus/exampleapp`
   * Create Docker Container and Test<br/>
     `docker run -p 8080:8080 nuttyoctopus/exampleapp`
   * Stop the container
     `docker kill nuttyoctopus/exampleapp`

3. Deploy docker image to kubernetes
   * Create deployment.yml file
   * Create kubernetes service, master, and nodes based of yml file
   * Test Kubernetes cluster
   * Stop the Kubernetes cluster