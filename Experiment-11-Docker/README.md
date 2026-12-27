# Experiment-11-Docker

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
_Write in your own words after running the program._
