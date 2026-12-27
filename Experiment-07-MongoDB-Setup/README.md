# Experiment-07-MongoDB-Setup

## Aim
Create database studentDB with collection students.

## Steps to run
```bash
mongosh setup.js
# Atlas: mongosh "YOUR_ATLAS_URI" setup.js
```

Manual commands for the record:
```js
use studentDB
db.createCollection("students")
db.students.insertOne({ rollNo: "CSE001", name: "Aarav Sharma", age: 20, branch: "CSE" })
db.students.find()
show dbs
show collections
```

## Result
_Write in your own words after running the program._
