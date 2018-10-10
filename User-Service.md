## User Service

**prefix :** ``` /users ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /    |
| Input  |    -    |
| Output |``` [{ id : String, firstname : String, lastname : String, created_at : String, updated_at : String }] ```|

**prefix :** ``` /user ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /{user_id}    |
| Input  |    Path Variable : ``` user_id : String ```    |
| Output |``` { id : String, firstname : String, lastname : String, created_at : String, updated_at : String } ```|

**prefix :** ``` /user ```

| Label  |  Value  |
|--------|---------|
| Method |   POST   |
| Route  |    /    |
| Input  |    Body : ``` { id : String, firstname : String, lastname : String} ```    |
| Output |    ``` { id : String, firstname : String, lastname : String, created_at : String, updated_at : String } ```    |