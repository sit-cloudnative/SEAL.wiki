## Quiz Question Service

**prefix :** ``` /quiz_questions ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /{quiz_questions_id}    |
| Input  |    Path Variable : ``` quiz_questions_id : String ```    |
| Output |``` { id : int, subject_id : int, question : [{ question : String, choice : [{ value : String, correct : boolean }], score : int }], no : int, max_score : int, time_start : String, time_end : String, created_at : String, updated_at : String } ```|
| Method |   GET   |
| Route  |    /subject/{subject_id}    |
| Input  |    Path Variable : ``` subject_id : String ```    |
| Output |``` [{ id : int, subject_id : int, question : [{ question : String, choice : [{ value : String, correct : boolean }], score : int }], no : int, max_score : int, time_start : String, time_end : String, created_at : String, updated_at : String }] ```|
| Method |   GET   |
| Route  |    /subject/{subject_id}/student    |
| Input  |    Path Variable : ``` subject_id : String ```    |
| Output |``` { id : int, subject_id : int, question : [{ question : String, choice : [String], score : int }], no : int, max_score : int, time_start : String, time_end : String, created_at : String, updated_at : String } ```|
| Method |   POST   |
| Route  |    /    |
| Input  |    Body : ``` [{ id : int, subject_id : int, question : [{ question : String, choice : [{ value : String, correct : boolean }], score : int }], no : int, time_start : String, time_end : String}] ```    |
| Output |    -    |
| Method |   PUT   |
| Route  |    /{quiz_questions_id}    |
| Input  |    Path Variable : ``` quiz_questions_id : String ``` Body : ``` [{ id : int, subject_id : int, question : [{ question : String, choice : [{ value : String, correct : boolean }], score : int }], no : int, time_start : String, time_end : String}] ```    |
| Output |    -    |
| Method |   DELETE   |
| Route  |    /{quiz_questions_id}    |
| Input  |    Path Variable : ``` quiz_questions_id : String ```    |
| Output |    ``` boolean ```    |