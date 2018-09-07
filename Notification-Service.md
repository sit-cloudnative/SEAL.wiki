## Notification Service

**prefix :** ``` /notifications```

| Label  |  Value  |
|--------|---------|
| Method | GET |
| Route  | /user/{user_id} |
| Input  | Path Variable : ```user_id : String``` |
| Output |``` [{ id: int, user_id: String, type: int, message: String, destination: int, read: bool, created_at: String, updated_at: String}] ```|
| Method | GET |
| Route | /type |
| Input | - |
| Output | ```[{id: int, name: String}]``` |
| Method | POST |
| Route | / |
| Input | Body : ```{user_id: String, type: int, message: String, destination: int}``` |
| Output | ```{ id: int, user_id: String, type: int, message: String, destination: int, read: bool, created_at: String, updated_at: String}``` |
| Method | PUT |
| Route | /{notification_id} |
| Input | Path Variable : ```notification_id : String``` |
|  | Body : ```{read: bool}``` |
| Output | ```{ id: int, user_id: String, type: int, message: String, destination: int, read: bool, created_at: String, updated_at: String}``` |
| Method | DELETE |
| Route | /{notification_id} |
| Input | Path Variable : ```notification_id : String``` |
| Output | ```bool``` |
