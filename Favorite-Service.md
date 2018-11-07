## Favorite Service

**prefix :** ``` /favorites```

| Label  |  Value  |
|--------|---------|
| Method | GET |
| Route  | /user/{user_id} |
| Input  | Path Variable : ```user_id : String``` |
| Output |``` [{ id : int, subject_id : int }] ```|

**prefix :** ``` /favorite```

| Label  |  Value  |
|--------|---------|
| Method | POST |
| Route | / |
| Input | Body : ```{ user_id: String, subject_id: int}``` |
| Output | ```{ id: int, user_id: String, subject_id: int, created_at: String, updated_at: String}``` |

**prefix :** ``` /favorite```

| Label  |  Value  |
|--------|---------|
| Method | DELETE |
| Route | /{favorite_id} |
| Input | Path Variable : ```favorite_id: int``` |
| Output | ```boolean``` |

## Database of favorites service
Table Name: favorites

|    | Column name |   Datatype   |
|----|-------------|--------------|
| pk |     id      |    INT(11)   |
|    |   user_id   | VARCHAR(255) |
|    |  subject_id |    INT(11)   |
|    |  created_at  | VARCHAR(255) |
|    |  updated_at  | VARCHAR(255) |