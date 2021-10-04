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

### Create command
```
db.collection_name.insert({})
```



### Add credential for admin db 
```
db.createUser({user:"root",pwd:"root",roles:[{role:"userAdminAnyDatabase",db:"admin"}]})
```