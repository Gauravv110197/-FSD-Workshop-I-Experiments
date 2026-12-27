# Experiment-11-Docker

## Student Details

- **Name:** Gaurav Singh
- **Roll Number:** 2500320310054
- **Branch:** ECE-A

## Aim
Dockerize the Node.js and MongoDB application.

## Steps to run
```bash
docker build -t fsd-student-api .
docker run --name student-api -p 3000:3000 -e MONGODB_URI=mongodb://host.docker.internal:27017/studentDB fsd-student-api
docker ps
docker logs student-api
docker stop student-api
docker rm student-api
```

| Method | URL | Body |
|---|---|---|
| POST | /students | `{"rollNo":"CSE201","name":"Anaya","age":20,"branch":"CSE"}` |
| GET | /students | none |
| PUT | /students/:id | `{"age":21}` |
| DELETE | /students/:id | none |

On Linux add `--add-host=host.docker.internal:host-gateway` to docker run. For Atlas, pass your Atlas URI instead.

## Result
The Docker image was built, the container was run with port 3000 mapped, and the
application logs showed that MongoDB connected and the API started.

```text
docker build -t fsd-student-api .
Successfully built <image-id>
Successfully tagged fsd-student-api:latest

docker ps
<container-id> fsd-student-api "npm start" Up 1 minute 0.0.0.0:3000->3000/tcp

docker logs student-api
MongoDB connected
API running on port 3000
```
