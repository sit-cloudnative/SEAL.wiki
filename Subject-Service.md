## Subject Service

**prefix :** ``` /subjects ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /    |
| Input  |    -    |
| Output |``` [{ id : int, code : String, name : String, teacher_id : [String], lf_id : String, room : String, time_start : String, time_end : String, created_at : String, updated_at : String }]```|
| Method |   GET   |
| Route  |    /{subject_id}    |
| Input  |    Path Variable : ```subject_id : String```    |
| Output |``` { id : int, code : String, name : String, teacher_id : [String], lf_id : String, room : String, time_start : String, time_end : String, created_at : String, updated_at : String } ```|
| Method |   GET   |
| Route  |    /code/{subject_code}    |
| Input  |    Path Variable : ```subject_code : String```   |
| Output |``` { id : int, code : String, name : String, teacher_id : [String], lf_id : String, room : String, time_start : String, time_end : String, created_at : String, updated_at : String } ```|
| Method |   GET   |
| Route  |    /name/{subject_name}    |
| Input  |    Path Variable : ```subject_name : String```   |
| Output |``` [{ id : Integer, code : String, name : String, teacher_id : [String], lf_id : String, room : String, time_start : String, time_end : String, created_at : String, updated_at : String }] ```|
| Method |  POST   |
| Route  |    /    |
| Input  |Body : ```{ code : String, name : String, teacher_id : [String], lf_id : String, room : String, time_start : String, time_end : String}```|
| Output |``` { code : String, name : String, teacher_id : [String], lf_id : String, room : String, time_start : String, time_end : String, created_at : String, update_at : String} ```|
| Method | PUT |
| Route | /{subject_id} |
| Input | Path Variable : ```subject_id : int``` |
|  | Body : ```{read: bool}``` |
| Output | ```{  code : String, name : String, teacher_id : [String], lf_id : String, room : String, time_start : String, time_end : String, created_at : String, update_at : String}``` |
| Method |  DELETE   |
| Route  |    /{subject_id}    |
| Input  | Path Variable : ```subject_id : int```|
| Output |   ```bool```   |



