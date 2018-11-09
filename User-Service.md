## User Service

**prefix :** ``` /users ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /    |
| Input  |    -    |
| Output |``` [{ id : Long, password : String, firstname : String, lastname : String, department : String, faculty : String, year : int, image : String, created_at : String, updated_at : String }] ```|

**prefix :** ``` /user ```

| Label  |  Value  |
|--------|---------|
| Method |   POST   |
| Route  |    /signin    |
| Input  |    Body : ``` { id : Long, password : String } ```    |
| Output |    ``` Boolean ```    |

## Database of user service
Table Name: user

|    | Column name |   Datatype   |
|----|-------------|--------------|
| pk |     id      |    BIGINT(11)   |
|    |   password   | VARCHAR(255) |
|    |  firstname |    VARCHAR(255)   |
|    |   lastname   | VARCHAR(255) |
|    |  department |    VARCHAR(255)   |
|    |  faculty |    VARCHAR(255)   |
|    |  year |    INT(11)   |
|    |  image |    VARCHAR(255)   |
|    |  created_at  | VARCHAR(255) |
|    |  updated_at  | VARCHAR(255) |