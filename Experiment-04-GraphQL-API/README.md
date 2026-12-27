# Experiment-04-GraphQL-API

## Aim
Basic GraphQL API with Express.

## Steps to run
```bash
npm install
node server.js
# open http://localhost:4000/graphql
```

Queries:
```graphql
query { students { id name age branch } }
query { student(id: "1") { name branch } }
```
graphql is kept at version 15 because express-graphql does not support 16.

## Result
_Write in your own words after running the program._
