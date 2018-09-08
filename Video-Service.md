## Video Service

**prefix :** ``` /videos ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /{video_id}    |
| Input  |    Path Variable : ``` video_id : String ```    |
| Output |``` { id : int, subject_id : int, path : String, created_at : String, updated_at : String } ```|
| Method |   GET   |
| Route  |    /subject/{subject_id}    |
| Input  |    Path Variable : ``` subject_id : String ```    |
| Output |``` [{ id : int, subject_id : int, path : String, created_at : String, updated_at : String }] ```|
| Method |   POST   |
| Route  |    /    |
| Input  |    Body : ``` { subject_id : int, path : String } ```    |
| Output |    ``` { id : int, subject_id : int, path : String, created_at : String, updated_at : String } ```    |
| Method |   DELETE   |
| Route  |    /{video_id}    |
| Input  |    Path Variable : ``` video_id : String ```    |
| Output |    ``` bool ```    |