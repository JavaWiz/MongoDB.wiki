### To see databases
```
show dbs
```
### To use database
```
use databasename
```
### To list all collections
```
show collections
```
### Create Commands
```
db.collection_name.insertOne(data, options)
db.collection_name.insertMany(data, options)
```
### Read Commands
```
db.collection_name.find(filter, options)
db.collection_name.findOne(filter, options) - Find first match record
```
### Update Commands
```
db.collection_name.updateOne(filter, data, options)
- Example: db.collection_name.updateOne({age: 18}, {$set:{status:'adult'}})
db.collection_name.updateMany(filter, data, options)
- Example: db.collection_name.updateMany({}, {$set:{status:'adult'}) - Empty {} means it will select all documents
db.collection_name.replceOne(filter, data, options) - Replace a document entirely with a new document
```
### Delete Commands
```
db.collection_name.deleteOne(filter, data, options)
db.collection_name.deleteMany(filter, data, options)
```

### Add credential for admin db 
```
db.createUser({user:"root",pwd:"root",roles:[{role:"userAdminAnyDatabase",db:"admin"}]})
```