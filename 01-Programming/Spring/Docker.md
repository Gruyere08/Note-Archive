# Dockerizing and application

## Important concepts:

### Docker image
A Docker image is a read-only template used to create Docker containers. An image basically contains everything needed to create a container, like application files
required libraries, dependencies, configuration and instructions for what should run. The image itself does not run, it can be seen as a blueprint to create a container.

### Docker container
A Docker container is a running, isolated instance of a Docker image. It's what actually executes the application. An image can be used to create multiple containers. Each container is an isolated environment with its own processes, filesystem view, network configuration, etc.
The important relationship is:

Image = template
Container = running instance of that template

### Dockerfile
A Dockerfile is a text file containing instructions for building a Docker image.
#### Relationship:
Dockerfile → Image → Container

### Creating a .jar file
To create a `.jar` file we must use the following maven command
```
.\mvnw clean package
```

### Verifying our jar
To verify that our .jar file is created properly, we can run it from a separate terminal with the following command
```
java -jar .\target\name_of_the_file.jar
```

### Creating a basic docker file
At the root of the project, we will create a file named exactly `Dockerfile` with no extra extension. Inside we will put something simple at first.
```docker
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/Equipos_API-0.0.1-SNAPSHOT.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Here's what each instruction means:
1. FROM eclipse-temurin:21-jre — Starts with an image containing a Java 21 runtime. Your application needs Java to execute, and this gives the container that runtime.
2. WORKDIR /app — Sets /app as the working directory inside the container. If it doesn't exist, Docker creates it.
3. COPY ... — Copies your JAR from your computer into the image, naming it app.jar.
4. EXPOSE 8080 — Documents that the application listens on port 8080 inside the container. It doesn't actually publish the port to your computer.
5. ENTRYPOINT [...] — Defines the command Docker executes when the container starts. In this case, it launches your Spring Boot application.

### Building the image
After creating the Dockerfile, we will execute the following command to create our image
```shell
docker build -t image-label .
```
- docker build tells Docker to build an image.
- -t image-label gives the image a name (a tag). "image-label" should be replaced with the desired tag.
- . tells Docker to use the current folder as its build context — the files Docker is allowed to access for this build.

### Checking for images
If there are no errors, we can check if our image exists with the following command.
```shell
docker images
```

### Running the app in a container
To run the app in a container we run the following command.
```shell
docker run -p 8080:8080 image-label
```

## Some extra junk
### Stopping a container
```shell
Ctrl + C
```

### Some useful commands
- docker ps |	Lists running containers
- docker ps -a |	Lists all containers
- docker stop ID |	Stops a running container
- docker start ID |	Starts an existing stopped container
- docker rm ID |	Deletes a stopped container

### Running a container in the background
```shell
docker run -d -p 8080:8080 --name convenient-name-for-container image-name
```
- `docker run`:	Create and start a container
- `-d`:	Detached mode: run in the background
- `-p 8080:8080`:	Map the ports
- `--name convenient-name-for-container`:	Give the container a convenient name
- `equipos-api`:	Use this image

Once the container is running this way, you can check its logs with:

```shell
docker logs CONTAINER
```

or check the continuously with:
```shell
docker logs -f CONTAINER
```
Using the Ctrl + C command while in this state will just stop the logs instead of stopping the container

## Cheat Sheet
- Build image:	`docker build -t equipos-api .`
- List images:	`docker images`
- Run container:	`docker run -p 8080:8080 equipos-api`
- Run in background:	`docker run -d -p 8080:8080 equipos-api`
- List running containers:	`docker ps`
- List all containers:	`docker ps -a`
- View logs:	`docker logs CONTAINER`
- Stop container:	`docker stop CONTAINER`
- Start stopped container:	`docker start CONTAINER`
- Remove container:	`docker rm CONTAINER`
