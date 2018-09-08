## User Service

**prefix :** ``` /users ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /    |
| Input  |    -    |
| Output |``` [{ id : String, name : String, surname : String, role : [String], created_at : String, updated_at : String }] ```|
| Method |   GET   |
| Route  |    /{user_id}    |
| Input  |    Path Variable : ``` user_id : String ```    |
| Output |``` { id : String, name : String, surname : String, role : [String], created_at : String, updated_at : String } ```|
| Method |   GET   |
| Route  |    /role/{role_name}    |
| Input  |    Path Variable : ``` role_name : String ```    |
| Output |``` [{ id : String, name : String, surname : String, role : [String], created_at : String, updated_at : String }] ```|
| Method |   POST   |
| Route  |    /    |
| Input  |    Body : ``` { name : String, surname : String, role : [String] } ```    |
| Output |    ``` { id : String, name : String, surname : String, role : [String], created_at : String, updated_at : String } ```    |
| Method |   PUT   |
| Route  |    /{user_id}    |
| Input  |    Path Variable : ``` user_id : String ``` |
| | Body : ``` { name : String, surname : String, role : [String] } ```    |
| Output |    ``` { id : String, name : String, surname : String, role : [String], created_at : String, updated_at : String } ```    |
| Method |   DELETE   |
| Route  |    /{user_id}    |
| Input  |    Path Variable : ``` user_id : String ```    |
| Output |    ``` bool ```    |