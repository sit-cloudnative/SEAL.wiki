## Subject Service

**prefix :** ``` /subjects ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /    |
| Input  |    -    |
| Output |``` [{ id : Integer, code : String, name : String, teacher_id : [String], lf_id : String, room : String, time_start : String, time_end : String, created_at : String, updated_at : String }]```|

## Subject Service

**prefix :** ``` /subjects ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /{subject_code}    |
| Input  |    -    |
| Output |``` { id : Integer, code : String, name : String, teacher_id : [String], lf_id : String, room : String, time_start : String, time_end : String, created_at : String, updated_at : String } ```|