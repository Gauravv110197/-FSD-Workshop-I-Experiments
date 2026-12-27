# Experiment-10-Git-GitHub

## Aim
Push the Express and MongoDB project to GitHub with README, .gitignore and clean structure.

## Steps to run
```bash
npm install
cp .env.example .env
npm start
```

| Method | URL | Body |
|---|---|---|
| POST | /students | `{"rollNo":"CSE201","name":"Anaya","age":20,"branch":"CSE"}` |
| GET | /students | none |
| PUT | /students/:id | `{"age":21}` |
| DELETE | /students/:id | none |

## Stack
Node.js, Express, MongoDB, Mongoose.

## Git commands used
```bash
git init
git add .
git commit -m "Initial student REST API"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main
```
Run `git init` and `git remote add` only once, in the repository root.

## Result
_Write in your own words after running the program._
