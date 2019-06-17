

# User

``` typescript

var userSchema = Schema({
    name: String,
    username: String,
    email: String,
    password: String,
    image: String
});

```

# Team
```typescript
    var teamSchema = Schema({
        name: String,
        teamManager: { type: Schema.Types.ObjectId, ref: 'user' },
        integrants: [{
        user: { type: Schema.Types.ObjectId, ref: 'user' },
        role: String
    }]
});
```
# Task
```typescript
    var taskSchema = Schema({
       name: String,
       description: String,
       deadline: Date,
       labels: [{ type: Schema.Types.ObjectId, ref: 'label' }],
       taskOwner: [{ type: Schema.Types.ObjectId, ref: 'user' }],
       project:[{type: Schema.Types.ObjectId, ref: 'project'}],
       status: String,
       progress: Number
   });
```

# Project
```typescript
    var projectSchema = Schema({
       projectOwner: {type: Schema.Types.ObjectId, ref: 'user'},
       name: String,
       description: String,
       developerTeam: { type: Schema.Types.ObjectId, ref: 'team' },
       files: []
    });
```

# Label
```typescript
    var labelSchema = Schema({    
       name: String,
       color: String
    });


```