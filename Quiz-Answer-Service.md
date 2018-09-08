## Quiz Answer Service

**prefix :** ``` /quiz_answers ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /{quiz_question_id}    |
| Input  |    Path Variable : ``` quiz_question_id : String ```    |
| Output |``` { id : int, user_id : String, quiz_question_id : int, answer : [String], submit_at : String, created_at : String, updated_at : String } ```|
| Method |   GET   |
| Route  |    /quiz_question/{quiz_question_id}    |
| Input  |    Path Variable : ``` quiz_question_id : String ```    |
| Output |``` [{ id : int, user_id : String, quiz_question_id : int, answer : [String], submit_at : String, created_at : String, updated_at : String }] ```|
| Method |   POST   |
| Route  |    /    |
| Input  |    Body : ``` { user_id : String, quiz_question_id : int, answer : [String], submit_at : String } ```    |
| Output |    { id : int, user_id : String, quiz_question_id : int, answer : [String], submit_at : String, created_at : String, updated_at : String }    |