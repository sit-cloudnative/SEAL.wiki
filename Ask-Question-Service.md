## Subject Service

**prefix :** ``` /subjects ```

| Label  |  Value  |
|--------|---------|
| Method |   GET   |
| Route  |    /{ask_question_id}    |
| Input  |    Path Variable : ```ask_question_id : int```    |
| Output |``` { id : Integer ,user_id : String, video_id : int, question : String, created_at : String, updated_at : String}```|
| Method |   GET   |
| Route  |    /video/{video_id}    |
| Input  |    Path Variable : ```video_id : int```    |
| Output |``` [{ id : Integer ,user_id : String, video_id : int, question : String, created_at : String, updated_at : String}]```|
| Method |   GET   |
| Route  |    /user/{user_id}    |
| Input  |    Path Variable : ```user_id : String```    |
| Output |``` [{ id : Integer ,user_id : String, video_id : int, question : String, created_at : String, updated_at : String}]```|
| Method |   POST   |
| Route  |    /    |
| Input  |    Body : ```{user_id : String, video_id : int, question : String}```    |
| Output |``` [{ id : Integer ,user_id : String, video_id : int, question : String, created_at : String, updated_at : String}]```|
| Method |   PUT   |
| Route  |    /{ask_question_id}    |
| Input  |    Path Variable : ```ask_question_id : int```|
|        |    Body : ```{user_id : String, video_id : int, question : String}```    |
| Output |``` [{ id : Integer ,user_id : String, video_id : int, question : String, created_at : String, updated_at : String}]```|
| Method |   DELETE   |
| Route  |    /{ask_question_id}    |
| Input  |    Path Variable : ```ask_question_id : int```|
| Output |``` bool ```|

