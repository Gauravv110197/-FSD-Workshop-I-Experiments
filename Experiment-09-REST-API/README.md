# Experiment-09-REST-API

## Aim
REST API using Express and MongoDB.

## Steps to run
```bash
npm install
cp .env.example .env
node server.js
```

| Method | URL | Body |
|---|---|---|
| POST | /students | `{"rollNo":"CSE201","name":"Anaya","age":20,"branch":"CSE"}` |
| GET | /students | none |
| PUT | /students/:id | `{"age":21}` |
| DELETE | /students/:id | none |

## Result
_Write in your own words after running the program._
