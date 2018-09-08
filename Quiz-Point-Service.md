## Quiz Point Service

**prefix :** ``` /quiz_points ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /user/{user_id}/subject/{subject_id}    |
| Input  |    Path Variable : ``` user_id : String, subject_id : String ```    |
| Output |``` [{ id : int, quiz_question_id : int, score : int, max_score : int, subject_id : int, created_at : String, updated_at : String }] ```|
| Method |   GET   |
| Route  |    /quiz_question/{quiz_question_id}    |
| Input  |    Path Variable : ``` quiz_question_id : int ```    |
| Output |``` [{ id : int, user_id: String, quiz_question_id : int, score : int, max_score : int, subject_id : int, created_at : String, updated_at : String }] ```|
| Method |   POST   |
| Route  |    /    |
| Input  |    Body : ``` { user_id : String, quiz_question_id : int, quiz_answer_id : int} ```    |
| Output |    ``` [{ id : int, user_id: String, quiz_question_id : int, score : int, max_score : int, subject_id : int, created_at : String, updated_at : String }] ```    |