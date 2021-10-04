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

#To enter or use given collection

use collectionname


show users


#add credential for admin db 

db.createUser({user:"root",pwd:"root",roles:[{role:"userAdminAnyDatabase",db:"admin"}]})


netsh int ip reset c:\resetlog.txt