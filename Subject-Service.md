## Subject Service

**prefix :** ``` /subjects ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /    |
| Input  |    -    |
| Output |``` [{ id : Integer, code : String, name : String, teacher_id : [String], lf_id : String, room : String, time_start : String, time_end : String, created_at : String, updated_at : String }]```|
| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /{subject_id}    |
| Input  |    -    |
| Output |``` { id : Integer, code : String, name : String, teacher_id : [String], lf_id : String, room : String, time_start : String, time_end : String, created_at : String, updated_at : String } ```|
| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /code/{subject_code}    |
| Input  |    -    |
| Output |``` { id : Integer, code : String, name : String, teacher_id : [String], lf_id : String, room : String, time_start : String, time_end : String, created_at : String, updated_at : String } ```|
| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /name/{subject_name}    |
| Input  |    -    |
| Output |``` [{ id : Integer, code : String, name : String, teacher_id : [String], lf_id : String, room : String, time_start : String, time_end : String, created_at : String, updated_at : String }] ```|
| Label  |  Value  |
|--------|---------|
| Method |  POST   |
| Route  |    /    |
| Input  |``` { code : String, name : String, teacher_id : [String], lf_id : String, room : String, time_start : String, time_end : String} ```|
| Output |    -    |

| Label  |  Value  |
|--------|---------|
| Method |  PUT    |
| Route  |    /    |
| Input  |``` { code : String, name : String, teacher_id : [String], lf_id : String, room : String, time_start : String, time_end : String} ```|
| Output |    -    |
