## Upload Service

**prefix :** ``` /upload_files ```

| Label  |  Value  |
|--------|---------|
| Method |   POST   |
| Route  |    /    |
| Input  |``` { user_id : String, subject_id : int, file : String, file_name : String} ```    |
| Output |``` { id : int, user_id : String, file_name : String, created_at : String, updated_at : String} ```|