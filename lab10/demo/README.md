COMPS381F - Container Virtualization Using Docker
Introduction
This tutorial demonstrates how you run an express.js server, which requires an older version of Node (version 4), using container virtualization.
Steps
Run `server.js`. Make a note of the version of Node being used.
Register at Docker Hub and obtain your Docker User ID (`your-docker-id`).
Build a container image
```
   docker build -t "your-docker-id/oldnodejs" .
   ```
Check your container image.
```
   docker images
   ```
Run your container.
```
   docker run -d -p 8099:8099 your-docker-id/oldnodejs
   ```
Verify your container is running.
```
   docker ps
   ```
Open `localhost:8099` in your Web broswer.
Which version of Node is being used now?
Share your container image by uploading it to Docker Hub
```
   docker login
   docker push your-docker-id/oldnodejs
   ```
Notes
The following diagram summarizes what you have acheived in this tutorial.
![Docker Container](DockerContainer.png)
